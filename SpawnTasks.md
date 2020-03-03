
# Spawning Tasks
PFunc allows parallel execution of functions.  Let us explore this notion in a bit more detail.  A normal function call is executed sequentially. Furthermore, a sequence of function calls are also executed sequentially. However, it is often the case that there are function calls that can be executed at the same time without any harmful side effects.  In such cases, one can make use of PFunc to execute functions in parallel with respect to each other.  For example consider the problem of calculating the sum of an integer array.

```
int array_sum (int a[], int n) {
  int sum = 0;
  int i;
  for (i=0; i<n; ++i)  sum += a[i];

  return sum;
}
```

Now, suppose that we are to sum up an array of 100 elements. We could then invoke _array_sum_ as shown below:

```
int main () {
  int a[100];
  return array_sum (a, 100);
}
```

Although this serves our purpose, we could speed up the calculation by splitting the array into two and using _array_sum_ on each part:

```
int main () {  
  int a[100];
  return array_sum (a, 50) + array_sum (a+50, 50);
}
```

Once we have written the problem in this form, we can see that the two invocations of _array_sum_ can actually be executed in parallel. It is precisely such things that PFunc allows us to do.


## Creating work
In the introductory section above, we saw what PFunc allows us to do. However, the term \textbf{function} is broad, and as such, PFunc can only accept functions expressed in a particular form. In this section, we exposit on the functions that PFunc accepts. In brief, PFunc accepts work in two forms: as function pointers (C and *C++*), and function objects (*C++* only).  In this section, we explain the functions and function pointers that are accepted by PFunc.


### C-style pointers
PFunc accepts function pointers of the type _void (*)(void*)_. The example below demonstrates how one such function looks like.

```
void parallel_foo (void* arg) {
  char* string = (char*) arg;
  print ("PFunc task printing: ", string);
  return;
}
```

Note that the function only accepts a single argument of type _void*_. Because of the constraints of a statically typed language, PFunc cannot accept arbitrary function objects as tasks.  However, PFunc provides two function calls - _pfunc_pack_ and _pfunc_unpack_ to facilitate currying arguments to parallel functions (see [wiki:PackUnpack]).


### C++ function objects
PFunc also accepts C++ function objects (overloaded _operator()_) as work. However, using function objects as work requires some attention. As function objects name concrete types, users must decide if they have more than one _type_ of function object that needs to be parallelized. If so, then all the function objects must derive from a common base class, which can then be used as the type of the *Function object* feature during library instance generation. In the following sections, we explain how to generated library instance descriptions for both cases.

 * *Single function object:* In this case, for optimal performance, it is beneficial to explicitly name the function object that is going to be used at library instance description generation time. For example, consider the code sample given below:

```
/* Forward declaration */
struct parallel_foo;

/* Library instance description */
typedef pfunc::generator<cilkS, /* scheduling policy */
                         pfunc::use_default, /* compare */
                         parallel_foo> my_pfunc; /*function object*/

struct parallel_foo {
  ...
  ...
  void operator()() { ... };
};
```

In this case, _parallel_foo_ is the only function object that can be parallelized by the library instance _my_pfunc_. As the function object is explicitly named, PFunc avoids making virtual function calls when spawning tasks. Using one function object to parallelize suffices for many applications (eg., Fibonacci numbers).
 * *Multiple function objects:* In this case, users are required to name a common type during library instance description generation and have all their function objects derive from this type.  To facilitate this case, PFunc provides a built-in base type that users can derive from. The following example demonstrates the use of the common base type:

```
/* Library instance description */
typedef pfunc::generator<cilkS, /* scheduling policy */
                         pfunc::use_default, /* compare */
                         pfunc::use_default> my_pfunc; /*function object*/

/* First function object */
struct parallel_foo : public my_pfunc::functor {
  void operator()() { ... };
};

/* Second function object */
struct parallel_bar : public my_pfunc::functor {
  void operator()() { ... };
};
```

In the example above, _pfunc::use_default_ is used as the value for the *Function object* feature. As a result, PFunc uses a virtual base class that stipulates _operator()_. The type of this class can be accessed from the generated library instance description using the nested type _::functor_. Now, invocations of _operator()_ on both _parallel_foo_ and _parallel_bar_ can be parallelized.

Once we have initialized the library and created work (functions and function objects), we can parallelize execution of these work packets using PFunc. In addition to the work packets, each task is comprised of three additional details. These are:

 * *Attribute:* controls the execution of the task. PFunc provides suitable default value to this parameter.
 * *Group:* enables SPMD-style task groups. PFunc provides suitable default value to this parameter.
 * *Task handle:* a receipt for the spawned task. This handle can be used to query the status of the spawned task.

In C++, these types can be accessed as nested types of the generated library instance description. In C, these types are pre-generated.



### Spawning tasks in C
In this section, we will introduce parallelization of a simple function using PFunc by means of an example. Consider the code sample given below.

```

/* addrof() function returns the address of the passed parameter -- needed because ampersand is giving an error in wiki */

void parallel_foo (void* arg) {
  char* string = (char*) arg;
  print ("PFunc task number: ", string);
  return;
}

int main () {
  pfunc_cilk_task_t tasks[10];
  unsigned int num_queues = 4;
  const unsigned int num_threads_per_queue[] = {1,1,1,1};
  pfunc_cilk_taskmgr_t cilk_tmanager;
  int i;

  /* Initialize a global instance of the library */
  pfunc_cilk_taskmgr_init (addrof(cilk_tmanager), num_queues, num_threads_per_queue, NULL);

  /* Spawn the tasks */
  for (i=0; i<10; ++i) {
    pfunc_cilk_task_init (addrof(tasks[i]));
    pfunc_cilk_spawn_c (cilk_tmanager, tasks[i], NULL, NULL, parallel_foo, ltoa(i));
  }

  /* Wait for the tasks and clear the task handle */  
  for (i=0; i<10; ++i) {    
    pfunc_cilk_wait (cilk_tmanager, tasks[i]);    
    pfunc_cilk_task_clear (addrof(tasks[i]));
  }  
  
  /* Clear the library */
  pfunc_cilk_taskmgr_clear (addrof(cilk_tmanager));
  return 0;
}
```


In the above example, we have parallelized execution of _parallel_foo_ using PFunc. First, we initialize the Cilk-style library instance using the function call _pfunc_cilk_taskmgr_init_. In this example, we use task queues, 1 thread per queue and allow default values for thread affinities. Second, we spawn 10 instances of _parallel_foo_ using the function _pfunc_cilk_spawn_c_. In this example, we choose to use the default value (NULL) for both _attribute_ and _group_. Notice that the task handle has to be initialized (using _pfunc_cilk_task_init_) prior to its use in _pfunc_cilk_spawn_c_. This is required as the C types are mere pointers to their C++ counterparts. Third, we wait for the spawned tasks to finish using _pfunc_cilk_wait_ before clearing the task handles. Finally, we clear the initialized library using _pfunc_cilk_taskmgr_clear_. This deallocates all resources (threads and internal queues) that are in use by PFunc. Note that we could have use the global runtime facility provided by PFunc in this example by setting up _cilk_tmanager_ using _pfunc_cilk_init_.


### Spawning tasks in C++
In this section, we will parallelize the execution of a function object that is equivalent to the function parallelized in the previous section. The code is given below:

```
struct parallel_foo {
  void initialize (const int& _id) { id = _id; }
  void operator()() {
    std::cout << "PFunc task number:" << id << std::endl;
  }
  private:
  int id;
};

/* Library instance description */
typedef pfunc::generator<cilkS, /* scheduling policy */
                         pfunc::use_default, /* compare */
                         parallel_foo> my_pfunc; /*function object*/

int main () {
  my_pfunc::task tasks[10];
  parallel_foo work[10];
  unsigned int num_queues = 4;
  const unsigned int num_threads_per_queue[] = {1,1,1,1};

  /* Initialize an instance of the library */
  my_pfunc::taskmgr cilk_tmanager (num_queues, num_threads_per_queue);

  /* Make this instance the global runtime */
  pfunc::init (cilk_taskmgr);

  /* Spawn the tasks */
  for (int i=0; i<10; ++i) {
    work[i].initialize (i);
    pfunc::spawn (tasks[i], work[i]);
  }

  /* Wait for the tasks and clear the task handle */
  for (int i=0; i<10; ++i) pfunc::wait (tasks[i]);

  /* Clear the global runtime */
  pfunc::clear();

  return 0;
}
```

This example has many changes from its C counterpart. First, notice that we do not have to initialize objects such as _task_, _attribute_ or _group_ as they are initialized on construction. Second, default values for unused parameters such as _affinity_ (for _pfunc::init_), _attribute_ and _group_ (for _pfunc::spawn_) are filled in and consequently, there is no need to explicitly pass their values. Finally, notice that we use the global version of the functions _spawn_ and _wait_ because we set up _cilk_tmanager_ as our global runtime.


### Waiting on tasks
In the examples seen till now, we used _pfunc::wait_ (or _pfunc_<schedpolicy>_wait_) to wait on spawned tasks. However, there are multiple functions which allow users to check the status of spawned tasks. These are summarized in the table above.  Using these new functions, the waiting portion of the C code sample can be rewritten as:

```
pfunc_cilk_wait_all (cilk_tmanager, tasks, 10);
```

Similarly, the waiting portion of the C++ code sample can be rewritten as follows:

```
pfunc::wait_all (tasks, 10);
```