# RunLoop 概念

一般来讲，一个线程执行完毕任务后线程就会退出。如果我们需要一个线程能随时处理事务，非必要时待机就需要额外的代码逻辑：

>    function loop() {
      initialize();
      do {
        var message = get_next_msg();
        process_msg(message);
      } while (message != quit);
>    }

这种模型通常被称为[Event Loop](https://en.wikipedia.org/wiki/Event_loop),实现这种模型的关键点在于：如何处理事件/消息，如何让线程没有处理消息时休眠以避免占用资源、在消息到来时立刻被唤醒。

所以Runloop实际上就是一个对象，这个对象管理了其它需要处理的事件和消息，并提供了一个入口函数来执行event loop中的逻辑。线程执行完这个函数后，就会一直处于函数内部 \"接受消息-> 等待 -> 处理\" 的循环中，直到这个循环结束(比如传入的quit消息)。

在Apple系统中，苹果提供了两个对象:NSRunLoop 和 CFRunLoopRef，前者非线程安全并且在系统中常用，后者属于纯C函数的API，线程安全。

CFRunLoopRef 的代码是[**开源**](https://opensource.apple.com/source/CF/CF-855.17/CFRunLoop.c)的，你可以在这里 [**http://opensource.apple.com/tarballs/CF/**](http://opensource.apple.com/tarballs/CF/) 下载到整个CoreFoundation 的源码来查看 。苹果目前针对 `Swift` 又维护了一个跨平台版的： [**https://github.com/apple/swift-corelibs-foundation/**](https://github.com/apple/swift-corelibs-foundation/) ，喜欢Swift可以观摩下。

## RunLoop 与线程的关系

######这里先介绍个关键字 `volatile` :

> volatile 关键字提醒编译器注意它后面多定义的变量随时都可能改变，因此编译后的程序每次需要存储或者读取这个变量的时候，都会直接从内存地址中读取数据。如果没有volatile关键字，则编译器可能优化读取和存储，可能暂时使用寄存器中的值，如果这个变量由别的进程or线程更新的话，将出现不一致的现象。
> 
> volatile 本意是易变的，由于访问寄存器的速度要快过RAM，所以编译器一般会减少存取外部RAM的优化。
> 

	static int i = 0;
	
   	int main(void) {
    	...
 		while(1) {
 			if(i) dosomething();
 		}	
    }

	 void change0(void)
	 {
	 	i = 1;
	 }

程序的本意是希望在 **change0()** 产生时，在main函数中调用dosomething()函数。 但是编译器判断在 main 函数里面没有修改过i的值，因此可能只执行一次对i从某寄存器的读操作，以后判断都只能使用这个寄存器里面的 "i" 副本，导致if判断永远不会进。 这时候想让i正常生效，就需要在定义i的地方添加 `volatile` ，例如  `static volatile int i = 0`;

一般来说，volatile 用在如下几个地方:

1. 中断服务程序中修改的供其它程序检测的变量需要加volatile；
2. 多任务环境下各任务间共享的标志应该加volatile；
3. 存储器映射的硬件寄存器通常也要加volatile说明，因为每次对它的读写都可能有不同意义。

苹果不允许直接创建`RunLoop`，它只提供了两个自动获取的函数: **CFRunLoopGetMain()** 和 
**CFRunLoopGetCurrent()**，这俩内部逻辑如下：

```
// should only be called by Foundation
// t==0 is a synonym for "main thread" that always works

	static CFMutableDictionaryRef __CFRunLoops = NULL;
	static CFLock_t loopsLock = CFLockInit;


	CF_EXPORT CFRunLoopRef _CFRunLoopGet0(pthread_t t) {
	if (pthread_equal(t, kNilPthreadT)) {   /// 空t，则默认主线程
		t = pthread_main_thread_np();
	}
	
	__CFLock(&loopsLock);				/// 同步锁
	
	if (!__CFRunLoops) {             /// 创建一个主线程对应的 **runloop**,放在全局共享的字典内。
		__CFUnlock(&loopsLock);      /// 解锁
		CFMutableDictionaryRef dict = CFDictionaryCreateMutable(kCFAllocatorSystemDefault, 0, NULL, &kCFTypeDictionaryValueCallBacks);
		CFRunLoopRef mainLoop = __CFRunLoopCreate(pthread_main_thread_np());
		CFDictionarySetValue(dict, pthreadPointer(pthread_main_thread_np()), mainLoop);
		if (!OSAtomicCompareAndSwapPtrBarrier(NULL, dict, (void * volatile *)&__CFRunLoops)) {
			CFRelease(dict);
		}
		CFRelease(mainLoop);
		__CFLock(&loopsLock);
	}
	
	/// 从全局字典中寻找当前线程对应的 runloop
	CFRunLoopRef loop = (CFRunLoopRef)CFDictionaryGetValue(__CFRunLoops, pthreadPointer(t));
	__CFUnlock(&loopsLock);
	
	if (!loop) {
		CFRunLoopRef newLoop = __CFRunLoopCreate(t);
		__CFLock(&loopsLock);
		loop = (CFRunLoopRef)CFDictionaryGetValue(__CFRunLoops, pthreadPointer(t));
		if (!loop) {		/// 从去全局共享的字典取不到loop时直接创建一个新的赋值，所以外部不用创建runloop。
			CFDictionarySetValue(__CFRunLoops, pthreadPointer(t), newLoop);
			loop = newLoop;
		}
		
	// don't release run loops inside the loopsLock, because CFRunLoopDeallocate may end up taking it
		__CFUnlock(&loopsLock);
		CFRelease(newLoop);
	}
	
	if (pthread_equal(t, pthread_self())) {
		_CFSetTSD(__CFTSDKeyRunLoop, (void *)loop, NULL);
		if (0 == _CFGetTSD(__CFTSDKeyRunLoopCntr)) {
	   		_CFSetTSD(__CFTSDKeyRunLoopCntr, (void *)(PTHREAD_DESTRUCTOR_ITERATIONS-1), (void (*）(void*))__CFFinalizeRunLoop);
		}
	}
	
	return loop;
}

CFRunLoopRef CFRunLoopGetMain(void) {
	CHECK_FOR_FORK();
	static CFRunLoopRef __main = NULL; // no retain needed
	if (!__main) 
		__main = _CFRunLoopGet0(pthread_main_thread_np()); // no CAS needed 获取主线程
	return __main;
}


CFRunLoopRef CFRunLoopGetCurrent(void) {
    CHECK_FOR_FORK();
    CFRunLoopRef rl = (CFRunLoopRef)_CFGetTSD(__CFTSDKeyRunLoop);
    if (rl) return rl;
    return _CFRunLoopGet0(pthread_self()); // pthread_self() 获取当前线程
}

```

从上面代码可以看出，线程跟Runloop之间是一一对应的，其关系是保存在一个全局共享的Dictionary里。线程刚创建出来的时候并不会有Runloop，只有主动去获取Runloop时，检测对应线程中没有时才会创建。Runloop的销毁是发生在线程结束时，你只能在一个线程的内部获取其 RunLoop (主线程除外)。


## RunLoop 对外接口

在CoreFoundation里面关于RunLoop有5个类：

1.CGRunLoopRef
2.CFRunLoopModeRef
3.CFRunLoopSourceRef
4.CFRunLoopTimerRef
5.CFRunLoopObserverRef

其中CFRunLoopModeRef类并没有对外暴露，只是通过CFRunLoopRef的接口进行了封装。

![RunLoop](https://blog.ibireme.com/wp-content/uploads/2015/05/RunLoop_0.png)

一个RunLoop包含若干个Mode,每个Mode又包含若干个Source/Timer/Observer 。每次调用RunLoop的主函数时，只能指定其中一个Mode，这个Mode被称作 `CurrentMode`。 如果需要切换Mode，只能退出Loop再重新指定一个Mode进入。这样做主要是为了分割开不同组的Source/Timer/Observer,让其互不影响。

**CFRunLoopSourceRef** 是事件产生的地方，Source有两个版本:`Source0` 和 `Source1`.
* Source0 只包含了一个回调(函数指针)，它并不能主动触发事件。使用时，你需要先调用CFRunLoopSourceSignal(source)，将这个 Source 标记为待处理，然后手动调用CFRunLoopWakeUp(runloop)来唤醒 RunLoop,让其处理这个事件。 通常用来处理UIEvent,CFSocket这样的事件
* Source1 包含了一个mach_port和一个回调(函数指针)，被用于通过内核和其他线程相互发送消息。这种 Source 能主动唤醒 RunLoop 线程， 其原理下面会讲。

**CFRunLoopTimerRef** 是基于时间的触发器，它和NSTimer 是 toll-free bridged 的，可以混用。其包含一个时间长度和一个回调(函数指针)。 当其加入到RunLoop时，RunLoop会注册对应的时间点，当时间点到时，RunLoop会被唤醒以执行那个回调。

**CFRunLoopObserverRef** 是观察者，每个 Observer 都包含了一个回调(函数指针)，当RunLoop 的状态发生变化时，观察者就能通过回调接受到这个变化。 可以观测的时间点有以下几个:

>```
    /* Run Loop Observer Activities */
    typedef CF_OPTIONS(CFOptionFlags, CFRunLoopActivity) {
    	kCFRunLoopEntry = (1UL << 0),		     // 即将进入Loop
    	kCFRunLoopBeforeTimers = (1UL << 1),  // 即将处理 Timer
    	kCFRunLoopBeforeSources = (1UL << 2), // 即将处理 Source
    	kCFRunLoopBeforeWaiting = (1UL << 5), // 即将进入休眠
    	kCFRunLoopAfterWaiting = (1UL << 6),  // 即将唤醒
    	kCFRunLoopExit = (1UL << 7),		     // 即将退出Loop
    	kCFRunLoopAllActivities = 0x0FFFFFFFU //所有状态
    }; 
>```


上面的 Source / Timer / Observer 被统称为 **mode item**，一个 item 可以被同时加入多个mode。 但一个 item 被重复加入同一个 mode 时是不会有效果的。 如果一个 mode 中一个item 都没有，则 RunLoop 会直接退出，不进入循环。


## RunLoop 的 Mode

`CFRunLoopMode` 和 `CFRunLoop` 的结构大致如下： **CFRunLoopMode 在.c里面定义，不为外面暴露**

>```
	typedef struct __CFRunLoopMode *CFRunLoopModeRef;
	struct __CFRunLoopMode {
   		CFRuntimeBase _base;
    	pthread_mutex_t _lock;	/* must have the run loop locked before locking this */
    	CFStringRef _name;		/* Mode name, e.g. kCFRunLoopDefaultMode */
    	Boolean _stopped;
    	char _padding[3];
    	CFMutableSetRef _sources0;		/* 不能主动触发事件,只接受一个函数回调 ,Set */
    	CFMutableSetRef _sources1;		/* 包含一个mach_port 和 函数回调 , Set */
    	CFMutableArrayRef _observers;	/* Observer Array */
    	CFMutableArrayRef _timers;		/* timers Array */
    	CFMutableDictionaryRef _portToV1SourceMap;
    	__CFPortSet _portSet;
    	CFIndex _observerMask;
#if USE_DISPATCH_SOURCE_FOR_TIMERS
    	dispatch_source_t _timerSource;
    	dispatch_queue_t _queue;
    	Boolean _timerFired; // set to true by the source when a timer has fired
    	Boolean _dispatchTimerArmed;
#endif
#if USE_MK_TIMER_TOO
    	mach_port_t _timerPort;
    	Boolean _mkTimerArmed;
#endif
#if DEPLOYMENT_TARGET_WINDOWS
    	DWORD _msgQMask;
    	void (*_msgPump)(void);
#endif
    uint64_t _timerSoftDeadline; /* TSR */
    uint64_t _timerHardDeadline; /* TSR */
};

	
>	struct __CFRunLoop {
    CFRuntimeBase _base;
    pthread_mutex_t _lock;			/* locked for accessing mode list */
    __CFPort _wakeUpPort;			// used for CFRunLoopWakeUp 
    Boolean _unused;
    volatile _per_run_data *_perRunData;              // reset for runs of the run loop
    pthread_t _pthread;
    uint32_t _winthread;
    CFMutableSetRef _commonModes;
    CFMutableSetRef _commonModeItems;	     /* Set<Source/Timer/Observer> */
    CFRunLoopModeRef _currentMode;		    /* 每次设置当前mode时，需要退出RunLoop,设置新的RunLoop mode */
    CFMutableSetRef _modes;				    /* Set  */
    struct _block_item *_blocks_head;
    struct _block_item *_blocks_tail;
    CFAbsoluteTime _runTime;
    CFAbsoluteTime _sleepTime;
    CFTypeRef _counterpart;
	};
	
>```

在RunLoop中有个概念叫 "CommonModes": 一个 Mode 中可以将自己标记为 **Common**(通过将其 ModeName 添加到 RunLoop 的“commonModelItems”中) 属性。每当 RunLoop 的内容发生变化时， RunLoop 都会自动将 _commonModeItems 里的 Source/Observer/Timer同步到具有 "Common" 标记的所有Mode里。

应用场景举例: 主线程的 RunLoop里有两个预置的 Mode: kCFRunLoopDefaultMode 和 UITrackingRunLoopMode。这两个 Mode 都已经被标记为 "Common" 属性。DefaultMode 是 App平时所处的状态，TrackingRunLoopMode 是追踪ScrollView 滑动时的状态。 当你创建一个Timer并添加到 DefaultMode时，Timer会得到重复回调，但此时滑动一个TableView时,RunLoop会将mode切换为 TrackingRunLoopMode，这时 Timer 就不会被回调，并且也不影响到滑动操作。

* NSDefaultRunLoopMode: 默认，空闲状态
* UITrackingRunLoopMode: ScrollView 滑动时
* UIInitializationRunLoopMode: 启动时
* NSRunLoopCommonModes: Mode集合


CFRunLoop对外暴露的管理 Mode 接口有下面几个:
>```
	CF_EXPORT CFStringRef CFRunLoopCopyCurrentMode(CFRunLoopRef rl);
	CF_EXPORT CFArrayRef CFRunLoopCopyAllModes(CFRunLoopRef rl);
	/* 添加Common Mode */
	CF_EXPORT void CFRunLoopAddCommonMode(CFRunLoopRef rl, CFStringRef mode);
	/* 在模式中运行 */
	CF_EXPORT SInt32 CFRunLoopRunInMode(CFStringRef mode, CFTimeInterval seconds, Boolean returnAfterSourceHandled);
>```


>```
	你好
	
	
	
	

>```



## Cocoa 会涉及到RunLoop的
* 系统级:GCD 、 mach kernel 、 block 、 pthread
* 应用级:NSTimer、UIEvent、Autorelease、NSObject(NSDelayedPerforming)、NSObject(NSThreadPerformAddition)、CADisplayLink、CATransition、CAAnimation、dispatch_get_main_queue()（GCD中的dispatch到 main queue 的 block 会被dispatch到main RunLoop执行）、NSPort、NSURLconnection、AFNetworiking(这个第三方网络请求框架是使用开启新线程中添加自己的 runloop 监听事件)


## 在Main thread 堆栈中所处位置
堆栈在底层是 `start(dyld)`,往上依次是`main`,`UIApplication(main.m)` -> `GSEventRunModel(Graphic Services)` -> `RunLoop(包含CFRunLoopRunSpecific,__CFRunLoopRun,__CFRunLoopDoSources0, CFRUNLOOP_IS_CALLING_OUT_TO