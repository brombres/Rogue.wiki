## Syntax
    block
      ...
      if (...) escapeBlock
      ...
    endBlock

    block v1 [, v2=expression, ...]
      ...
    endBlock

## Examples

### Example 1

    block
      alpha
      if (stop_early) escapeBlock
      beta
    endBlock

### Example 2
    local x=1, y=2
    @trace x,y     # x:1,y:2
    block x=3, y=4
      @trace x,y   # x:3,y:4
    endUse
    @trace x,y     # x:1,y:2
    
### Example 3
    block temp_result = calculation
      process( temp_result )
    endBlock
