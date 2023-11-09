# Action.rogue
<a name="class-Action"><h2>class Action</h2></a>

extends <a href="Control-Library-API#class-StateExtendedType">State&lt;&lt;Action&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>delta_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
0 = not started </td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>default&#95;duration()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


# EasedValue.rogue
<a name="class-EasedValueOAOA$DataTypeCACA"><h2>class EasedValue<<$DataType>></h2></a>

extends <a href="Control-Library-API#class-TargetValueDataType">TargetValue&lt;&lt;$DataType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration_fn</td><td>Function($DataType)-&gt;Real64</td><td></td></tr>
<tr>
<td>initial_value</td><td>$DataType</td><td></td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>start_time_ms</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>target_value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( initial_value:$DataType, [duration=0.5:<a href="Core-Library-API#class-Real64-primitive">Real64</a>], [progress_fn=ProgressFn.QUADRATIC:Function(Real64)-&gt;Real64], [duration_fn=null:Function($DataType)-&gt;Real64] )</td><td></td><td></td></tr>
<tr>
<td>init( initial_value:$DataType, duration_fn:Function($DataType)-&gt;Real64, [progress_fn=ProgressFn.QUADRATIC:Function(Real64)-&gt;Real64] )</td><td></td><td></td></tr>
<tr>
<td>delta()</td><td>$DataType</td><td></td></tr>
<tr>
<td>progress()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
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
<td>BACK</td><td>Function_1181</td><td></td></tr>
<tr>
<td>BACK_EASY_OUT</td><td>Function_1184</td><td></td></tr>
<tr>
<td>BACK_IN</td><td>Function_1182</td><td></td></tr>
<tr>
<td>BACK_OUT</td><td>Function_1183</td><td></td></tr>
<tr>
<td>BOUNCE</td><td>Function_1185</td><td></td></tr>
<tr>
<td>BOUNCE_IN</td><td>Function_1186</td><td></td></tr>
<tr>
<td>BOUNCE_OUT</td><td>Function_1187</td><td></td></tr>
<tr>
<td>CIRCULAR</td><td>Function_1188</td><td></td></tr>
<tr>
<td>CIRCULAR_IN</td><td>Function_1189</td><td></td></tr>
<tr>
<td>CIRCULAR_OUT</td><td>Function_1190</td><td></td></tr>
<tr>
<td>CUBIC</td><td>Function_1191</td><td></td></tr>
<tr>
<td>CUBIC_IN</td><td>Function_1192</td><td></td></tr>
<tr>
<td>CUBIC_OUT</td><td>Function_1193</td><td></td></tr>
<tr>
<td>ELASTIC</td><td>Function_1194</td><td></td></tr>
<tr>
<td>ELASTIC_IN</td><td>Function_1195</td><td></td></tr>
<tr>
<td>ELASTIC_OUT</td><td>Function_1196</td><td></td></tr>
<tr>
<td>EXPONENTIAL</td><td>Function_1197</td><td></td></tr>
<tr>
<td>EXPONENTIAL_IN</td><td>Function_1198</td><td></td></tr>
<tr>
<td>EXPONENTIAL_OUT</td><td>Function_1199</td><td></td></tr>
<tr>
<td>LINEAR</td><td>Function_1200</td><td></td></tr>
<tr>
<td>QUADRATIC</td><td>Function_1201</td><td></td></tr>
<tr>
<td>QUADRATIC_IN</td><td>Function_1202</td><td></td></tr>
<tr>
<td>QUADRATIC_OUT</td><td>Function_1203</td><td></td></tr>
<tr>
<td>QUARTIC</td><td>Function_1204</td><td></td></tr>
<tr>
<td>QUARTIC_IN</td><td>Function_1205</td><td></td></tr>
<tr>
<td>QUARTIC_OUT</td><td>Function_1206</td><td></td></tr>
<tr>
<td>QUINTIC</td><td>Function_1207</td><td></td></tr>
<tr>
<td>QUINTIC_IN</td><td>Function_1208</td><td></td></tr>
<tr>
<td>QUINTIC_OUT</td><td>Function_1209</td><td></td></tr>
<tr>
<td>SINE</td><td>Function_1210</td><td></td></tr>
<tr>
<td>SINE_IN</td><td>Function_1211</td><td></td></tr>
<tr>
<td>SINE_OUT</td><td>Function_1212</td><td></td></tr>
<tr>
<td>SMOOTHERSTEP</td><td>Function_1214</td><td></td></tr>
<tr>
<td>SMOOTHSTEP</td><td>Function_1213</td><td></td></tr>
<tr>
<td>SNAPBOUNCE</td><td>Function_1215</td><td></td></tr>
</table>


# State.rogue
<a name="class-StateOAOA$ExtendedTypeCACA"><h2>class State<<$ExtendedType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( fn:Function() )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>create( fn:Function(Real64), duration:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, [progress_fn=ProgressFn.LINEAR:Function(Real64)-&gt;Real64] )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>operator+( a:$ExtendedType, b:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>operator|( a:$ExtendedType, b:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait( duration:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>wait&#95;for( condition:Function()-&gt;Logical, [duration=Rogue::_Doc_Gen_ExtendedType.INDEFINITE:<a href="Core-Library-API#class-Real64-primitive">Real64</a>] )</td><td>$ExtendedType</td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>delta_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
0 = not started </td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( duration:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, [progress_fn=ProgressFn.LINEAR:Function(Real64)-&gt;Real64], &indefinite )</td><td></td><td></td></tr>
<tr>
<td>also( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>and&#95;then( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>and&#95;then&#95;also( state:$ExtendedType )</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>change&#95;state( new_state:$ExtendedType )</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>default&#95;duration()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>describe()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exit&#95;state()</td><td></td><td></td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>insert&#95;next( state:$ExtendedType )</td><td></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last()</td><td>$ExtendedType</td><td>
Returns the last state in this chain </td></tr>
<tr>
<td>make&#95;indefinite()</td><td></td><td></td></tr>
<tr>
<td>make&#95;instant()</td><td></td><td></td></tr>
<tr>
<td>on&#95;finish()</td><td></td><td></td></tr>
<tr>
<td>on&#95;start()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>progress()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>start&#95;next()</td><td>$ExtendedType</td><td>
Finds the successor to this state, adjusts links if necessary, and returns it or the result of a call to its updated(). </td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>updated()</td><td>$ExtendedType</td><td></td></tr>
</table>


<a name="class-StateCallOAOA$ExtendedTypeCACA"><h2>class StateCall<<$ExtendedType>></h2></a>

extends <a href="Control-Library-API#class-StateExtendedType">State&lt;&lt;$ExtendedType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>delta_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>fn</td><td>Function()</td><td></td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
0 = not started </td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fn:Function(), [duration=Rogue::_Doc_Gen_ExtendedType.INSTANT:<a href="Core-Library-API#class-Real64-primitive">Real64</a>] )</td><td></td><td></td></tr>
<tr>
<td>on&#95;start()</td><td></td><td></td></tr>
</table>


<a name="class-StateCallWithProgressOAOA$ExtendedTypeCACA"><h2>class StateCallWithProgress<<$ExtendedType>></h2></a>

extends <a href="Control-Library-API#class-StateExtendedType">State&lt;&lt;$ExtendedType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>delta_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>fn</td><td>Function(Real64)</td><td></td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
0 = not started </td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fn:Function(Real64), duration:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, progress_fn:Function(Real64)-&gt;Real64 )</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
</table>


<a name="class-StateWaitOAOA$ExtendedTypeCACA"><h2>class StateWait<<$ExtendedType>></h2></a>

extends <a href="Control-Library-API#class-StateExtendedType">State&lt;&lt;$ExtendedType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>delta_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
0 = not started </td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( duration:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
</table>


<a name="class-StateWaitForOAOA$ExtendedTypeCACA"><h2>class StateWaitFor<<$ExtendedType>></h2></a>

extends <a href="Control-Library-API#class-StateExtendedType">State&lt;&lt;$ExtendedType&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>condition</td><td>Function()-&gt;Logical</td><td></td></tr>
<tr>
<td>delta_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td>$ExtendedType</td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
0 = not started </td></tr>
<tr>
<td>progress_fn</td><td>Function(Real64)-&gt;Real64</td><td></td></tr>
<tr>
<td>t</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( condition:Function()-&gt;Logical, [duration=Rogue::_Doc_Gen_ExtendedType.INDEFINITE:<a href="Core-Library-API#class-Real64-primitive">Real64</a>] )</td><td></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


