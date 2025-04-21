# Action.rogue
<a name="class-Action"><h2>class Action</h2></a>

extends <a href="Standard/Control-Library-API#class-StateExtendedType">State&lt;&lt;Action&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw&#95;fg()</td><td></td><td></td></tr>
</table>


# EasedValue.rogue
<a name="class-EasedValueOAOA$DataTypeCACA"><h2>class EasedValue<<$DataType>></h2></a>

extends <a href="Standard/Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>duration_fn</td><td>Function($DataType)-&gt;Real</td><td></td></tr>
<tr>
<td>initial_value</td><td>$DataType</td><td></td></tr>
<tr>
<td>progress_fn</td><td>Function(Real)-&gt;Real</td><td></td></tr>
<tr>
<td>start_time_ms</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>target_value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( initial_value:$DataType, [duration=0.5:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [progress_fn=ProgressFn.QUADRATIC:Function(Real)-&gt;Real], [duration_fn=null:Function($DataType)-&gt;Real] )</td><td></td><td></td></tr>
<tr>
<td>init( initial_value:$DataType, duration_fn:Function($DataType)-&gt;Real, [progress_fn=ProgressFn.QUADRATIC:Function(Real)-&gt;Real] )</td><td></td><td></td></tr>
<tr>
<td>delta()</td><td>$DataType</td><td></td></tr>
<tr>
<td>progress()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>set&#95;target&#95;value( new_target_value:$DataType )</td><td><a href="Standard/Control-Library-API#class-EasedValueDataType">EasedValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>set&#95;value( new_value:$DataType )</td><td><a href="Standard/Control-Library-API#class-EasedValueDataType">EasedValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>value()</td><td>$DataType</td><td></td></tr>
</table>


<a name="class-TargetValueOAOA$DataTypeCACA"><h2>class TargetValue<<$DataType>></h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>target_value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>set&#95;target&#95;value( target_value:$DataType )</td><td><a href="Standard/Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>set&#95;value( target_value:$DataType )</td><td><a href="Standard/Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>value()</td><td>$DataType</td><td></td></tr>
</table>


# ProgressFn.rogue
<a name="class-ProgressFn"><h2>class ProgressFn</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>BACK</td><td>Function_1569</td><td></td></tr>
<tr>
<td>BACK_EASY_OUT</td><td>Function_1572</td><td></td></tr>
<tr>
<td>BACK_IN</td><td>Function_1570</td><td></td></tr>
<tr>
<td>BACK_OUT</td><td>Function_1571</td><td></td></tr>
<tr>
<td>BOUNCE</td><td>Function_1573</td><td></td></tr>
<tr>
<td>BOUNCE_IN</td><td>Function_1574</td><td></td></tr>
<tr>
<td>BOUNCE_OUT</td><td>Function_1575</td><td></td></tr>
<tr>
<td>CIRCULAR</td><td>Function_1576</td><td></td></tr>
<tr>
<td>CIRCULAR_IN</td><td>Function_1577</td><td></td></tr>
<tr>
<td>CIRCULAR_OUT</td><td>Function_1578</td><td></td></tr>
<tr>
<td>CUBIC</td><td>Function_1579</td><td></td></tr>
<tr>
<td>CUBIC_IN</td><td>Function_1580</td><td></td></tr>
<tr>
<td>CUBIC_OUT</td><td>Function_1581</td><td></td></tr>
<tr>
<td>ELASTIC</td><td>Function_1582</td><td></td></tr>
<tr>
<td>ELASTIC_IN</td><td>Function_1583</td><td></td></tr>
<tr>
<td>ELASTIC_OUT</td><td>Function_1584</td><td></td></tr>
<tr>
<td>EXPONENTIAL</td><td>Function_1585</td><td></td></tr>
<tr>
<td>EXPONENTIAL_IN</td><td>Function_1586</td><td></td></tr>
<tr>
<td>EXPONENTIAL_OUT</td><td>Function_1587</td><td></td></tr>
<tr>
<td>LINEAR</td><td>Function_1588</td><td></td></tr>
<tr>
<td>QUADRATIC</td><td>Function_1589</td><td></td></tr>
<tr>
<td>QUADRATIC_IN</td><td>Function_1590</td><td></td></tr>
<tr>
<td>QUADRATIC_IN_INVERSE</td><td>Function_1593</td><td></td></tr>
<tr>
<td>QUADRATIC_INVERSE</td><td>Function_1592</td><td></td></tr>
<tr>
<td>QUADRATIC_OUT</td><td>Function_1591</td><td></td></tr>
<tr>
<td>QUADRATIC_OUT_INVERSE</td><td>Function_1594</td><td></td></tr>
<tr>
<td>QUARTIC</td><td>Function_1595</td><td></td></tr>
<tr>
<td>QUARTIC_IN</td><td>Function_1596</td><td></td></tr>
<tr>
<td>QUARTIC_OUT</td><td>Function_1597</td><td></td></tr>
<tr>
<td>QUINTIC</td><td>Function_1598</td><td></td></tr>
<tr>
<td>QUINTIC_IN</td><td>Function_1599</td><td></td></tr>
<tr>
<td>QUINTIC_OUT</td><td>Function_1600</td><td></td></tr>
<tr>
<td>SINE</td><td>Function_1601</td><td></td></tr>
<tr>
<td>SINE_IN</td><td>Function_1602</td><td></td></tr>
<tr>
<td>SINE_OUT</td><td>Function_1603</td><td></td></tr>
<tr>
<td>SMOOTHERSTEP</td><td>Function_1605</td><td></td></tr>
<tr>
<td>SMOOTHSTEP</td><td>Function_1604</td><td></td></tr>
<tr>
<td>SNAPBOUNCE</td><td>Function_1606</td><td></td></tr>
</table>


# State.rogue
<a name="class-StateOAOA$ExtendedType-$change-state-$exit-stateCACA"><h2>class State<<$ExtendedType,$change_state,$exit_state>></h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
Duration values 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( fn:Function() )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>create( fn:Function(Real), duration:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>operator+( a:$ExtendedType, b:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>operator|( a:$ExtendedType, b:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait( duration:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait&#95;for( condition:Function()-&gt;Logical, [duration=Rogue::_Doc_Gen_ExtendedType.INDEFINITE:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>yield()</td><td>$ExtendedType</td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( duration:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>$exit&#95;state()</td><td></td><td></td></tr>
<tr>
<td>$change&#95;state( new_state:$ExtendedType )</td><td></td><td></td></tr>
<tr>
<td>also( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>and&#95;then( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>and&#95;then&#95;also( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>call&lt;&lt;$method&#95;name&gt;&gt;()</td><td></td><td>
Calls specified method on this state and all concurrent states. </td></tr>
<tr>
<td>call&lt;&lt;$method&#95;name,$ArgType&gt;&gt;( arg:$ArgType )</td><td></td><td>
Calls specified method on this state and all concurrent states. </td></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>describe()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>insert&#95;next( state:$ExtendedType )</td><td></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last()</td><td>$ExtendedType</td><td>
Returns the last state in this chain </td></tr>
<tr>
<td>on&#95;execute()</td><td></td><td>
Override to automatically make duration INSTANT </td></tr>
<tr>
<td>on&#95;finish()</td><td></td><td></td></tr>
<tr>
<td>on&#95;start()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>progress()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>started()</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>updated()</td><td>$ExtendedType</td><td></td></tr>
</table>


<a name="class-StateOAOA$ExtendedTypeCACA"><h2>class State<<$ExtendedType>></h2></a>

extends <a href="Standard/Control-Library-API#class-StateExtendedTypechange_stateexit_state">State&lt;&lt;$ExtendedType,change_state,exit_state&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


<a name="class-StateYieldOAOA$ExtendedTypeCACA"><h2>class StateYield<<$ExtendedType>></h2></a>

extends $ExtendedType


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>update_count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
</table>


# UpdateTimer.rogue
<a name="class-UpdateTimer-OBcompoundCB"><h2>class UpdateTimer [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [ticks_per_second=60:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [tolerance=0.05:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [max_dt=0.1:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [time_fn=null:Function()-&gt;Real] )</td><td><a href="Standard/Control-Library-API#class-UpdateTimer-compound">UpdateTimer</a></td><td></td></tr>
<tr>
<td>create( interval:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, threshold:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, max_dt:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, time_fn:Function()-&gt;Real )</td><td><a href="Standard/Control-Library-API#class-UpdateTimer-compound">UpdateTimer</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>delta_ticks</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>interval</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>max_dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>threshold</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>time_debt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>time_fn</td><td>Function()-&gt;Real</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Control-Library-API#class-UpdateTimer-compound">UpdateTimer</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;UpdateTimer&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>update()</td><td>(dt:Real,delta_ticks:Int)</td><td></td></tr>
<tr>
<td>update( dt:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td>(dt:Real,delta_ticks:Int)</td><td></td></tr>
</table>


