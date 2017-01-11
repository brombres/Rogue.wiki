## Syntax

### Designating Tasks
    method method_name()->ReturnType [task]
      ...

    routine routine_name()->ReturnType [task]
      ...
    endRoutine

### Yielding execution within a Task
    yield

### Yielding execution while "returning" a value
    yield <value>

### Starting an Asynchronous Task
    task_routine_or_method.start

### Using a Task as a Coroutine/Generator
    local gen = task_routine_or_method : TaskWithResult<<Type>>
    println await gen  # first yielded or returned value
    println await gen  # second yielded or returned value
    ...

### Asynchronously waiting on a Task to finish
    local task = task_name.start : Task
    ...
    await task

## Description
Rogue's Task system is a way to implement asynchronous execution in a single-threaded fashion.

Methods and routines that are to be used as tasks should be given the `[task]` attribute.

Generally a method (or routine) is either spun off as an asynchronous task by calling `start()` on the method name or it is used as a coroutine and pumped with an `await` command.

`await` can only be used on task methods and can only be used from within task methods as well.

## Example
    # Fibonacci numbers using tasks
    print_fibonacci( 10 ).start

    routine print_fibonacci( count:Int32 ) [task]
      local gen = fibonacci_generator
      loop 10
        println await gen
      endLoop
    endRoutine

    routine fibonacci_generator->Int64 [task]
      local previous = 1 : Int64
      local current = 0 : Int64
      loop
        local next = previous + current
        previous = current
        current = next
        yield previous
      endLoop
    endRoutine

