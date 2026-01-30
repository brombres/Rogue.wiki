# Action.rogue
<a name="class-Action"><h2>class Action</h2></a>

extends <a href="Control-Library-API#class-ProgressStateExtendedType">ProgressState&lt;&lt;Action&gt;&gt;</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>global_timescale</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>is_started</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_state</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>timescale</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw&#95;over()</td><td></td><td></td></tr>
<tr>
<td>replace&#95;action( new_action:<a href="Control-Library-API#class-Action">Action</a> )</td><td></td><td></td></tr>
<tr>
<td>timescale()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


# ActiveState.rogue
<a name="class-ActiveStateOAOA$ExtendedTypeCACA"><h2>class ActiveState<<$ExtendedType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>if&#95;then( condition:Function()-&gt;Logical, if_true:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>if&#95;then&#95;else( condition:Function()-&gt;Logical, if_true:$ExtendedType, if_false:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>operator+( a:$ExtendedType, b:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>operator|( a:$ExtendedType, b:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>is_started</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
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
<td>cancel()</td><td></td><td>
Removes any next state and finishes this state. </td></tr>
<tr>
<td>cancel&#95;all()</td><td></td><td>
Cancels this state and all concurrent states </td></tr>
<tr>
<td>change( new_state:$ExtendedType )</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>describe()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exit()</td><td></td><td></td></tr>
<tr>
<td>find&#95;active&lt;&lt;$FindType&gt;&gt;()</td><td>$ExtendedType</td><td>
Returns any active state (this or a concurrent_state) that is instanceOf $FindType. </td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>handle&#95;activate()</td><td></td><td></td></tr>
<tr>
<td>handle&#95;deactivate()</td><td></td><td></td></tr>
<tr>
<td>handle&#95;finish()</td><td></td><td></td></tr>
<tr>
<td>insert&#95;next( state:$ExtendedType )</td><td></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last()</td><td>$ExtendedType</td><td>
Returns the last state in this chain </td></tr>
<tr>
<td>on&#95;activate()</td><td></td><td>
In an ActivateState, on_activate() and on_start() are both always called. In a ProgressState or Action, on_activate() is always called but on_start() is not called if the action is an instant action defining on_execute(). </td></tr>
<tr>
<td>on&#95;deactivate()</td><td></td><td></td></tr>
<tr>
<td>on&#95;finish()</td><td></td><td></td></tr>
<tr>
<td>on&#95;start()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>removing( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>start()</td><td></td><td></td></tr>
<tr>
<td>started()</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>updated()</td><td>$ExtendedType</td><td></td></tr>
</table>


# EasedValue.rogue
<a name="class-EasedValue"><h2>class EasedValue</h2></a>

extends <a href="Control-Library-API#class-EasedValueDataType">EasedValue&lt;&lt;Real&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>duration_fn</td><td>Function(Real)-&gt;Real</td><td></td></tr>
<tr>
<td>initial_value</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>progress_fn</td><td>Function(Real)-&gt;Real</td><td></td></tr>
<tr>
<td>start_time_ms</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>target_value</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


<a name="class-EasedValueOAOA$DataTypeCACA"><h2>class EasedValue<<$DataType>></h2></a>

extends <a href="Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>duration_fn</td><td>Function($DataType)-&gt;Real</td><td></td></tr>
<tr>
<td>initial_value</td><td>$DataType</td><td></td></tr>
<tr>
<td>progress_fn</td><td>Function(Real)-&gt;Real</td><td></td></tr>
<tr>
<td>start_time_ms</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>target_value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( initial_value:$DataType, [duration=0.5:<a href="Core-Library-API#class-Real-primitive">Real</a>], [progress_fn=ProgressFn.QUADRATIC:Function(Real)-&gt;Real], [duration_fn=null:Function($DataType)-&gt;Real] )</td><td></td><td></td></tr>
<tr>
<td>init( initial_value:$DataType, target_value:<a href="Core-Library-API#class-Real-primitive">Real</a>, duration:<a href="Core-Library-API#class-Real-primitive">Real</a>, [progress_fn=ProgressFn.QUADRATIC:Function(Real)-&gt;Real], [duration_fn=null:Function($DataType)-&gt;Real] )</td><td></td><td></td></tr>
<tr>
<td>delta()</td><td>$DataType</td><td></td></tr>
<tr>
<td>progress()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>reset( new_initial_value:<a href="Core-Library-API#class-Real-primitive">Real</a>, new_target_value:<a href="Core-Library-API#class-Real-primitive">Real</a>, [duration=null:<a href="Core-Library-API#class-OptionalDataType-compound">Real?</a>] )</td><td></td><td></td></tr>
<tr>
<td>set&#95;target&#95;value( new_target_value:$DataType )</td><td><a href="Control-Library-API#class-EasedValueDataType">EasedValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>set&#95;value( new_value:$DataType )</td><td><a href="Control-Library-API#class-EasedValueDataType">EasedValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>value()</td><td>$DataType</td><td></td></tr>
</table>


<a name="class-TargetValueOAOA$DataTypeCACA"><h2>class TargetValue<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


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
<td>set&#95;target&#95;value( target_value:$DataType )</td><td><a href="Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>set&#95;value( target_value:$DataType )</td><td><a href="Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>value()</td><td>$DataType</td><td></td></tr>
</table>


# ProgressFn.rogue
<a name="class-ProgressFn"><h2>class ProgressFn</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>BACK</td><td>Function_1867</td><td></td></tr>
<tr>
<td>BACK_EASY_OUT</td><td>Function_1870</td><td></td></tr>
<tr>
<td>BACK_IN</td><td>Function_1868</td><td></td></tr>
<tr>
<td>BACK_OUT</td><td>Function_1869</td><td></td></tr>
<tr>
<td>BOUNCE</td><td>Function_1871</td><td></td></tr>
<tr>
<td>BOUNCE_IN</td><td>Function_1872</td><td></td></tr>
<tr>
<td>BOUNCE_OUT</td><td>Function_1873</td><td></td></tr>
<tr>
<td>CIRCULAR</td><td>Function_1874</td><td></td></tr>
<tr>
<td>CIRCULAR_IN</td><td>Function_1875</td><td></td></tr>
<tr>
<td>CIRCULAR_OUT</td><td>Function_1876</td><td></td></tr>
<tr>
<td>CUBIC</td><td>Function_1877</td><td></td></tr>
<tr>
<td>CUBIC_IN</td><td>Function_1878</td><td></td></tr>
<tr>
<td>CUBIC_IN_INVERSE</td><td>Function_1881</td><td></td></tr>
<tr>
<td>CUBIC_INVERSE</td><td>Function_1880</td><td></td></tr>
<tr>
<td>CUBIC_OUT</td><td>Function_1879</td><td></td></tr>
<tr>
<td>CUBIC_OUT_INVERSE</td><td>Function_1882</td><td></td></tr>
<tr>
<td>ELASTIC</td><td>Function_1883</td><td></td></tr>
<tr>
<td>ELASTIC_IN</td><td>Function_1884</td><td></td></tr>
<tr>
<td>ELASTIC_OUT</td><td>Function_1885</td><td></td></tr>
<tr>
<td>EXPONENTIAL</td><td>Function_1886</td><td></td></tr>
<tr>
<td>EXPONENTIAL_IN</td><td>Function_1887</td><td></td></tr>
<tr>
<td>EXPONENTIAL_OUT</td><td>Function_1888</td><td></td></tr>
<tr>
<td>LINEAR</td><td>Function_1889</td><td></td></tr>
<tr>
<td>QUADRATIC</td><td>Function_1890</td><td></td></tr>
<tr>
<td>QUADRATIC_IN</td><td>Function_1891</td><td></td></tr>
<tr>
<td>QUADRATIC_IN_INVERSE</td><td>Function_1894</td><td></td></tr>
<tr>
<td>QUADRATIC_INVERSE</td><td>Function_1893</td><td></td></tr>
<tr>
<td>QUADRATIC_OUT</td><td>Function_1892</td><td></td></tr>
<tr>
<td>QUADRATIC_OUT_INVERSE</td><td>Function_1895</td><td></td></tr>
<tr>
<td>QUARTIC</td><td>Function_1896</td><td></td></tr>
<tr>
<td>QUARTIC_IN</td><td>Function_1897</td><td></td></tr>
<tr>
<td>QUARTIC_OUT</td><td>Function_1898</td><td></td></tr>
<tr>
<td>QUINTIC</td><td>Function_1899</td><td></td></tr>
<tr>
<td>QUINTIC_IN</td><td>Function_1900</td><td></td></tr>
<tr>
<td>QUINTIC_OUT</td><td>Function_1901</td><td></td></tr>
<tr>
<td>SINE</td><td>Function_1902</td><td></td></tr>
<tr>
<td>SINE_IN</td><td>Function_1903</td><td></td></tr>
<tr>
<td>SINE_OUT</td><td>Function_1904</td><td></td></tr>
<tr>
<td>SMOOTHERSTEP</td><td>Function_1906</td><td></td></tr>
<tr>
<td>SMOOTHSTEP</td><td>Function_1905</td><td></td></tr>
<tr>
<td>SNAPBOUNCE</td><td>Function_1907</td><td></td></tr>
</table>


# ProgressState.rogue
<a name="class-ProgressStateOAOA$ExtendedTypeCACA"><h2>class ProgressState<<$ExtendedType>></h2></a>

augments <a href="Control-Library-API#class-ProgressStateExtendedType">ProgressState&lt;&lt;$ExtendedType&gt;&gt;</a>

extends <a href="Control-Library-API#class-ActiveStateExtendedType">ActiveState&lt;&lt;$ExtendedType&gt;&gt;</a>


### Description
Duration values 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( fn:Function() )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>create( fn:Function(Real), duration:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait( duration:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait&#95;for( condition:Function()-&gt;Logical, [duration=Rogue::_Doc_Gen_ExtendedType.INDEFINITE:<a href="Core-Library-API#class-Real-primitive">Real</a>] )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait&#95;for( entity:<a href="Entity-Library-API#class-Entity">Entity</a> )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>yield()</td><td>$ExtendedType</td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>dt</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>is_started</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( duration:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>execute()</td><td></td><td>
Internal use </td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;execute()</td><td></td><td>
Override to automatically make duration INSTANT </td></tr>
<tr>
<td>progress()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>started()</td><td>$ExtendedType</td><td>
Starts the state if not already started, which can call on_execute(), but does not call update(). </td></tr>
<tr>
<td>timescale()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>updated()</td><td>$ExtendedType</td><td></td></tr>
</table>


<a name="class-ProgressStateYieldOAOA$ExtendedTypeCACA"><h2>class ProgressStateYield<<$ExtendedType>></h2></a>

extends $ExtendedType


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>update_count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
</table>


# UpdateTimer.rogue
<a name="class-UpdateTimer-OBcompoundCB"><h2>class UpdateTimer [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [ticks_per_second=60:<a href="Core-Library-API#class-Int-primitive">Int</a>], [tolerance=0.05:<a href="Core-Library-API#class-Real-primitive">Real</a>], [max_dt=0.1:<a href="Core-Library-API#class-Real-primitive">Real</a>], [time_fn=null:Function()-&gt;Real] )</td><td><a href="Control-Library-API#class-UpdateTimer-compound">UpdateTimer</a></td><td></td></tr>
<tr>
<td>create( interval:<a href="Core-Library-API#class-Real-primitive">Real</a>, threshold:<a href="Core-Library-API#class-Real-primitive">Real</a>, max_dt:<a href="Core-Library-API#class-Real-primitive">Real</a>, time_fn:Function()-&gt;Real )</td><td><a href="Control-Library-API#class-UpdateTimer-compound">UpdateTimer</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>delta_ticks</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>interval</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>max_dt</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>threshold</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>time_debt</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>time_fn</td><td>Function()-&gt;Real</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Control-Library-API#class-UpdateTimer-compound">UpdateTimer</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;UpdateTimer&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>update()</td><td>(dt:Real,delta_ticks:Int)</td><td></td></tr>
<tr>
<td>update( dt:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td>(dt:Real,delta_ticks:Int)</td><td></td></tr>
</table>


