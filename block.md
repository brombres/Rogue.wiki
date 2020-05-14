## Syntax
    block
      ...
      if (...) escapeBlock
      ...
    endBlock

    block v1 [, v2=expression, ...]
      ...
    endBlock

## Description
1. `block v` is equivalent to `block v = v`, where a new local `v` is created containing the value of an existing local or property also named `v`.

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
    block x, y=4
      ++x
      ++y
      @trace x,y   # x:2,y:5
    endBlock
    @trace x,y     # x:1,y:2
    
### Example 3
    block temp_result = calculation
      process( temp_result )
    endBlock
