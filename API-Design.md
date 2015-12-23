# Introduction
Writing a new wrapper for and API like MAMA is never going to be simple. There is a wealth of functionality exposed by a bundle of different classes, and indeed via a bunch of different languages - what is available in C differs occasionally from the C++, which is again slightly different from Java and C#. 

As such, I figured I might just start from scratch with Python. ;-)

## MAMA Basics
There is a generally accepted set of steps which should be taken when writing a MAMA application. Broadly, these are:

* Load any required Middleware and Payload bridges.
* Initialise the API with a call to `mama_open()`
* Create any required event queues (the default queue is created automatically).
* Create any required transports
* Fetch the data dictionary (if required)
* Create any required subscriptions
* Start dispatching on the default event queue (and any others) via `mama_start()`
* At some future point, stop dispatching on the event queues via `mama_stop()`
* Destroy subscriptions. 
* Destroy timers.
* Destroy IO objects.
* Destroy transports.
* Destroy event queues.
* Close the MAMA API via `mama_close()`

The challenge here is to make this process as simple and seamless as possible. The following sections discuss some of the ideas I have.

## Initialising MAMA and Loading Bridges
Typical use of MAMA is something along the lines of:

    mama_loadBridge(mBridge, "zmq");
    mama_open();
    ... do stuff ...
    mama_start();
    ... do stuff ...
    mama_stop();
    ... cleanup stuff ...
    mama_close();

Because MAMA is basically a singleton. I am pretty sure a lot of this complexity can be removed, so from python we should be able to do:

    import MamaPy
    
    Mama mama = MamaPy.getInstance('zmq')   # Calling mama_open, and loading the default middleware.
    mama.start()
    mama.stop()
    del mama