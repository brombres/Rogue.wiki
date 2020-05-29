## Syntax

    use v1=resource1 [, v2=resource2, ...]
      ...
    endUse

## Description
- At its core , `use` assigns resources to local variables within the scope of the `use` command.
- If an assigned variable already exists, its value is preserved and restored at the `endUse` command.
- If the resource provides the *Use Protocol* then `on_use()` and `on_end_use()` methods are called on the assigned expression to acquire and then return the used resource.

## Use Protocol
`use` will automatically call the following methods on a resource expression:

### on_use()->SomeType
Writing `use v = resource` becomes `local v = resource.on_use()`.

### on_end_use()
#### Syntax Variations
    on_end_use()
    on_end_use(v)
    on_end_use(Exception)
    on_end_use(v,Exception)
    on_end_use(Exception,v)
    on_end_use(...)->Exception

#### Description
- When a `use` block finishes and `on_use()` was used to obtain the used data, then `on_end_use()` is called with the used data (so that it can be appropriately recycled etc.) and/or an Exception reference.
- If no exception occurred in the block then the Exception reference will be null. If it's non-null then one can choose to return:
    1. That same exception or another exception, either of which will be thrown, or:
    2. Return `null` in which case the exception is suppressed.
- If `on_end_use()` has no return value (rather than type `Exception`) then any error will automatically be thrown after `on_end_use()` is over.
- If the `use` block contains a `return <value>` then it technically happens after `on_end_use()` has been called.

## Examples

### Example 1
    class Provider
      PROPERTIES
        resources = [1,2,3,4]

      METHODS
        method on_use->Int32
          if (resources.is_empty) return 0
          println "using " + resources.last
          return resources.remove_last

        method on_end_use( res:Int32 )
          println "returning " + res
          if (res) resources.add( res )
    endClass

    local provider = Provider()
    use a=provider, b=provider
      @trace a,b
    endUse

    # OUTPUT
    # using 4
    # using 3
    # a:4 b:3
    # returning 3
    # returning 4

### Example 2
    local x=1, y=2
    @trace x,y     # x:1,y:2
    use x=3, y=4
      @trace x,y   # x:3,y:4
    endUse
    @trace x,y     # x:1,y:2
    
### Example 3
    # Using 'use' to create temporary files

    use file = TempFile("test")
      trace file.filepath
      local printer = file.print_writer
      printer.println "Hello World!"
      printer.close
    endUse

    class TempFile( base_name:String )
      METHODS
        method on_use->File
          return File( "/tmp/$-$" (base_name,Random.int32->String(&hex)) )

        method on_end_use( file:File )
          if (file.exists) file.delete
    endClass
