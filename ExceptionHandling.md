
 Checking for errors following function calls has traditionally been under-rated. Many bugs in programs are due to improper handling of these errors or the failure to detect the errors as soon as they occur. This problem is more grave when it comes to parallel processing. PFunc provides a robust error checking mechanism in both its C and C++ interface. In this section, we will see examples of how this can be achieved in a user program.


## C++

PFunc continues the philosophy of C++ by providing robust exception handling mechanisms. PFunc's exception handling mechanism delivers exceptions thrown by a task across threads to the task that is waiting on it. In the case that the task throwing the exception has more than one task waiting on it, the thrown exception object is delivered to each of the waiting tasks.  All exceptions thrown by PFunc are derived from the base type _pfunc::exception_. The following example shows the use of PFunc's exception handling.

```
struct my_fn_object { 
  void operator () { 
    try { 
      ... 
    }
    catch (const pfunc::exception& error) { 
      std::cout << "Description: " << error.what () << std::endl;
      std::cout << "Trace: " << error.trace () << std::endl; 
      std::cout << "Code: " << error.code () << std::endl;
    } 
  }
};
```

PFunc's exceptions extend _std::exception_ to provide useful information to the users. There are three primary methods that help users in determining the cause of the error. These are:

|  Method | Explanation |
|---------|-------------|
| _pfunc::exception::what_ |  Describes the error in string format |
| _pfunc::exception::trace_ | Returns the stack trance of the calls through which this exception object was transported |
| _pfunc::exception::code_ | Useful when the exception was caused by a system call failure and returns the error number |

It is important to note that PFunc takes care to ensure that exceptions are transported across thread boundaries so that the exception is delivered to the calling function without loss of any information. This is an important as it gives sequential semantics to the program. All the errors that PFunc throws are of the type _pfunc::exception_generic_impl_, which is derived from _pfunc::exception_. This class is implemented to ensure seamless transfer of exceptions from one thread to another. Another important point to note is that if, during execution, PFunc encounters any other exception (eg., _std::bad_alloc_), it converts it into an exception of the type _pfunc::exception_generic_impl_.  This is done so as to enable transfer of standard exceptions between threads. For performance, exception handling is *disabled* by default and can be enabled using a compile time flag.


## Forwarding exceptions
When an exception object is thrown by a task that is deeply nested, it is often necessary to propogate this exception all the way to the top-level task. In order to propagate exceptions up the stack, it is necessary to first convert them into objects of type _pfunc::exception_. Consider the following example that demonstrates this use case:

```
struct my_fn_object { 
  void operator () { 
    try { 
      ... 
    }
    catch (const pfunc::exception& error) { 
      pfunc::exception* clone = error.clone();
      clone->add_to_trace (": from my_fn_object at " PFUNC_FILE_AND_LINE()); 
      clone->rethrow ();
    } 
  }
};
```

In the above example, any error that is caught by _my_fn_object_ is rethrown for higher-level tasks to catch. This is achieved using the following functions:

| Method | Explanation |
|--------|-------------|
| _pfunc::exception::clone_ | Creates a replica of the exception object | 
| _pfunc::exception::add_to_trace_  | Appends a string that is used by _trace_ | 
| _pfunc::exception::rethrow_ | Throw's the cloned exception object |


## C
In C, there is no support for exceptions. All PFunc C APIs return an integer that tells us how the function call proceeded. The error code returned by C APIs are equivalent to that returned by _pfunc::exception::code_ inC++.  PFunc defines a number of error values that *should* be checked for to ensure that the calls to PFunc have succeeded. As PFunc does not store the return value of the preceeding calls, it is unable to detect presence of earlier errors. For more information, refer to the function documentation to check the possible errors that can be returned by each call.  Here is an example of how one might check for errors in C.

```
void my_fn (void*) {
  if (PFUNC_SUCCESS != (error = pfunc_init (...))) {
    switch (error) {
      case PFUNC_INITIALIZED: /* error message */
                              break;
      case PFUNC_NOMEM: /* error message */
                        break; 
      case PFUNC_ERROR: /* error message */
                        break;
      default: break;                  
    }
  }
}
```

Note that all the error values returned by the C interface are less than zero and *do not* clash with the system error codes such as EINVAL, EBUSY, etc.
