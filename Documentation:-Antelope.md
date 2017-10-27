[Antelope](http://dl.acm.org/citation.cfm?id=2070974) is a lightweight, relational database management system for resource-constrained IoT devices. It has been designed to run on top of a file system such as [Coffee](https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-Coffee).

## Programming Antelope

When using Antelope in Contiki-NG, one typically writes the query and processing functionality at the top level in a process, so that one can yield control back to the scheduler cooperatively.

At least two different variables are needed to issue queries and process their results: a handle of type `db_handle_t` and a result of type `db_result_t`. The handle variable is used to be able to refer to a single query over multiple functions calls to Antelope. The result variable stores the result of a database query, indicating whether it succeeded or failed. Since the handle typically needs to be kept over multiple Contiki-NG process schedulings, we make it static rather than to store it on the stack.

```c
  static db_handle_t handle;
  db_result_t result;
```

The database must be initialized before using it for the first time after the OS started:

```c
  db_init();
```

After that, queries can be submittet by using the `db_query()`function. The first argument is the aforementioned handle, whereas the second argument is a string expressed in the Antelope Query Language (AQL).

```
  for(;;) {
    result = db_query(&handle, aql_string);
    if(DB_ERROR(result)) {
      printf("Query \"%s\" failed: %s\n",
             (char *)aql_string, db_get_result_message(result));
      db_free(&handle);
      continue;
    }

    if(!db_processing(&handle)) {
      printf("OK\n");
      continue;
    }

    db_print_header(&handle);

    /* The processing loop shown below can be inserted here. */
  }
```

The processing loop after a query has been issued can look as follows. Each time a tuple has been processed by Antelope, it yields control back to the caller so that the caller, in turn, can yield control back to the scheduler cooperatively. This is required in operating systems such as Contiki-NG.

```c
    while(db_processing(&handle)) {
      PROCESS_PAUSE();
      result = db_process(&handle);
      switch(result) {
      case DB_GOT_ROW:
        /* The processed tuple matched the condition in the query. */
        db_print_tuple(&handle);
        break;
      case DB_OK:
        /* A tuple was processed, but did not match the condition. */
        continue;
      case DB_FINISHED:
        /* The processing has finished. */
        printf("OK\n");
      default:
        if(DB_ERROR(result)) {
          printf("Processing error: %s\n", db_get_result_message(result));      
        }
        db_free(&handle);
        break;
      }
    }
  }
```

## Antelope Query Language (AQL)