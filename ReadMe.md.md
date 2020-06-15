# Logger Lib

### Introduction 

Logging is an important part in the software development and helps for troubleshooting when something goes wrong in the software at customer side. To reproduce the scenario properly,  logging of messages at appropriate severity level is a must.This  is an attempt to make pythonic way of logging like obj.debug("sample message");  and Macro based Logging logger::DEBUG("sample message"). 

### Features

* ### Ways to Log messages

There are ways methods to log  the messages using this lib 

### [Method 1] Object based Approach 
 * Create an Object of class Logger.

Example 

``` cpp
 logger::Logger log_obj; 
```

 * Log the message at an appropriate levels.
Example 

 ` log_obj.Debug("sample message");  `


Outcome this method will log the data as only essential parameters such as 

`[logger name][log level][message]`

### [Method 2] Macro based Approach.

 ` logger::DEBUG("sample message"); `

Outcome  This methods captures extra information other than essential ones.

` [date][time][filename][line number][calling function name][logger name][logger level][message] `

## Configuration
###  LogLevels and their severity.

There are 5 log levels at which message will be logged namely
* OFF -> HIGHEST SEVERITY 
* FATAL 
* ERROR
* DEBUG 
* WARN 
* TRACE--> LOW SEVERITY 

### Selective Logging.

This feature enables user to filter or log those message only which are equal or  higher in severity level than the  desired log level.

Example 

`logger::Logger log_obj;    `

`log_obj.SetLogLevel(logger::log_level::DEBUG);`

Then all the messages at higher priority which are OFF, FATAL, ERROR and DEBUG will be logged and rest will be ignored.
 
### Changing Logger Name

By default logger names is  "default logger" and can be changes via following methods :- 

a) Using obj

```cpp
logger::Logger log_obj;
log_obj.SetLoggerName("new logger name");
```

b)Using MACRO 

`logger::SET_LOGGER_NAME("new logger name");`

### Default Formatter and Default Sink

Default formatter formats the data and places in square brackets form

1. For object based method 

`[logger name][log level][message]`

2. For Macro based Approach 
` [date][time][filename][line number][calling function name][logger name][logger level][message]`


Default Sink 
This accepts the default formatter as an argument and record the data  in logs.txt file irrespective of any method.

Note
1. One method will not affect the setting to other one.  
2. By default all the log messages will be logged in the same logs.txt file irrespective of any method .

## Creating user defined Formatter and Sink.

User defined Formatter can be created by deriving the class from abstract class IFormatter .

Example 

//can be formatter of any kind.
`
class UserDefinedFormatter::public IFormatter
{
std::string format()//some function defintion.

};
`


// can be any sink wenserver etc.
`class UserdefinedSink: public ISink
{
//Implement Ctor.
//Implenent Record Function.

};`


### Installation

**1. Header only library**

Just include the include directory.
```cmake
add_executable(<user_target_name> <user source file>)
target_include_directories(<user_target_name> INTERFACE 
	$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
	$<INSTALL_INTERFACE:include>)
```

**2. Direct Linking**

Logger is implemented as interface library and can be linked as follows:-

```cmake
add_executable(<user_target_name> <user source file>)
target_link_libraries(<user_target_name> logger_lib)
```

**3. Using find_package()**

```cmake 
find_package(logger_lib)
if(logger_lib_FOUND) 
{
  add_executable(<user_target_name> <user source file>)
  target_link_libraries(<user_target_name> logger_lib)
}
endif()
```


