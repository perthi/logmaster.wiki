#Introduction
Logmaster is logging system that lets you write custom log messages in the code using printf formatting.
Messages can be written according to various log levels, or sub systems.

It consist of two major parts
* The logging system itself
* An exception handling system that formats the log messages exactly the same way as the logging system in addition to throwing an exception where the exception is the log message object

The logging system can be configured for various sub system. It is possible to set different loglevel for different sub systems. The available sub systems are configured using XML

From the logging systems point of view exception are just a subsystem, that is when an exception is thrown using the exception system ,then a log message of sub-type exception wit severity ERROR or FATAL is generated. These messages is written to log files just as any other log message.

# Concepts
There are a couple of concepts that is important to understand in order to use the Logmaster successfully. These concepts are explained briefly below.

> * logging level
> * logging sub system
> * logging target
> * logging format
> * logging macros


## Logging Level 
The log level refers to the severity of a message and the logging system.  The current logging lelve of the logging system is compared with the logging level of the log message to decide wether or not a message should be generated. 

Example: Lets  the log level is ERROR, then the message
> G_INFO("This is a message");

Will not be generated because  because the severity of the message is INFO which is less severe than ERROR.

However the messages

> G_ERROR("This is a message");
> G_FATAL("This is a message");

Will be generated because the severity of the message is either equal to or more severe than the current configuration of the logging system.

The number of log levels is configurable via XML however it should rarely be necessary to modify these settings. The interpretation and use of the various log levels is a matter of taste, but is indicated below together with the levels.

By default the following log levels are defined

* DEBUG    messages that might be useful during debugging, but are otherwise not very interesting
* INFO     messages that might be useful but are typically not necessary to show during normal operation
* WARNING  messages indicating that is not  some condition that is not normal, but its still safe to operate the software
* ERROR message indication a malfunction on or condition that is not expected
* FATAL Critical event or condition that would normally cause an abort of the system or serious malfunction

In addition there is special log level that must be used only for debugging. This level is called FORCE_DEBUG and has special meaning in the system. A FORCE_DEBUG message will always be written to the console (an all other targets) regardless of the configuration of the logging system. This is done for convenience during development so that it is not necessary to modify the logging system to write anything to screen. FORCE_DEBUG should never be used in a production system.
Example: > FORCE_DEBUG("This message is always written"),

## Sub Systems
The log messages can be divided in to several sub systems (e.eg categories). The sub division into categories is vertical to the logging levels, meaning that for each sub system there is a complete set of logging macros for each level. A sub system can be for instance messages that is only related to the database. If on want to write
a message related to the database, one would typically write something like.

> DB_INFO("some information from the database ");

The message will indicate that the severity is INFO and that the sub system is database, the generated message would look something like

> <Info:Database>          22:55:36; ../;helloworld.cpp;main;[line 38]	some information from the database


This subdivisions into categories facilitates the following two important  features
* It makes it possible to filer out relevant messages from the log file or the logging database
* It makes it possible to configure different parts of the system with different log levels. A typical use case is that on is for instance debugging the database so all messages is needed for this sub system, however one is not interested in any messages form other parts of the system so these messaged can be turned off.

# Documentation
This page contain only very basic documentation. Full documentation can be obtained by downloading the source code and run doxygen. It will generate bot html and pdf documentation of usage, as well as full class documentation


# Quick Start by Examples
## Simple log message
Writing a log message easy. The syntax is exactly the same as for printf
```c++
#include <logging/LLogApi.h>
using namespace LOGMASTER
SET_LOG_LEVE("--all-info"); // Writ out all Log messages with loglevel INFO and above
int age = 42;
G_INFO("The age of the universe is %d", 42);

```

## Simple Assert Statement
Each log macro also has an "assert" version that takes an expression as the first argument
and writes a message if the condition fails, and the corresponding loglevel is set.
```c++
SET_LOGLEVEL("--all-off --all-fatal"); //loglevel is ERROR for all subsystems
int one =1;
int two = 2;

 // nothing written because log level is FATAL which is more sever than the log message which is just ERROR
G_ASSERT_ERROR( one == two, "%d and %d are not equal", one, two );

// Written, assertion failed (because on is not equal to two), and also the log level is set  to FATAL
G_ASSERT_FATAL( one == two, "%d and %d are not equal", one, two ); 
```

## Simple Exception
```c++

try
{
  EXCEPTION( "This is an exception" ); 
}
catch( GException &e )
{
   cout << e.what() << endl; // prints out the full message according to the format settings << endl;
   cout << e.GetMessageL()->fMsgBody << endl; // print out  "This is an exception" 
}

```


## Simple Exception with Assert
```c++
#include <exception/GException.h>
int one =1;
int two = 2;

try
{
   G_ASSERT_EXCEPTION( one == two, "%d and %d are not equal", one, two ); 
}
catch( GException &e )
{
   cout << e.what() << endl; // prints out the full message according to the format settings
}

```

#Configuration of the Logging System



#Auto Generation of source Macros code for the Logging system



