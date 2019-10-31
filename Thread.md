# Thread Framework v 1.0.0
**Thread** - is framework where:
* _Add expressions for create, edit, stop and just work with threads_
* _Add classes for work with threads_
# Classes
## Thread
**Thread** - is _the class that is needed to express the threads_ - DEFAULT - PUBLIC  
Parents ierarchy: _void -> Thread_
## ThreadPriority
**ThreadPriority** - is _the enumeration for express the priorities of threads_ - ENUM - PUBLIC  
Parents ierarchy: _void -> int -> ThreadPriority_
# Variables
1. **CurrentThread** - PUBLIC - get current thread - `AbortThread : @CurrentThread ;`
# Expressions
1. **StartThreadExpression** - `StartThread` - start thread - `StartThread : @thread ;`
2. **AbortThreadExpression** - `AbortThread` - abort thread - `AbortThread : @thread ;`
3. **JoinThreadExpression** - `JoinThread` - blocks the calling thread until the thread represented by this instance terminates - `JoinThread : @thread, <100:int> ;`
