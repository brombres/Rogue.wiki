<a name="Introspection"><h1>Introspection</h1></a>

## MethodInfo.rogue
<a name="class-MethodInfo"><h3>class MethodInfo</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>method_table</td><td><a href="#class-ListDataType">MethodInfo[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init_class()</td><td></td><td></td></tr>
<tr>
<td>call_global_method( call_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, fnptr:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, args:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td>
args<br>&nbsp;&nbsp;A single arg, a @[list], or 'undefined'.<br></td></tr>
<tr>
<td>call_object_method( call_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, fnptr:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, context:<a href="Core-Library-API#class-Value-compound">Value</a>, args:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td>
context<br>&nbsp;&nbsp;The context object to call the method on.<br><br>args<br>&nbsp;&nbsp;A single arg, a @[list], or 'undefined'.<br></td></tr>
<tr>
<td>create( method_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, is_global:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>call_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_global</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>method_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parameters</td><td><a href="#class-ListDataType">ParameterInfo[]</a></td><td></td></tr>
<tr>
<td>return_type_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>signature</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_context_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>return_type()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_context()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>call( [context_or_args=undefined:<a href="Core-Library-API#class-Value-compound">Value</a>] )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td>
Call this global or object method.<br><br>context_or_args<br>&nbsp;&nbsp;Global methods: a single arg, a @[list], or 'undefined'.<br>&nbsp;&nbsp;Object methods: call context<br></td></tr>
<tr>
<td>call( context:<a href="Core-Library-API#class-Value-compound">Value</a>, args:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td>
Call this object method.<br><br>context<br>&nbsp;&nbsp;The context object to call the method on.<br><br>args<br>&nbsp;&nbsp;A single arg, a @[list], or 'undefined'.<br></td></tr>
</table>


<a name="class-ParameterInfo-OBcompoundCB"><h3>class ParameterInfo [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a>, type_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Introspection-Library-API#class-ParameterInfo-compound">ParameterInfo</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parameter_module_name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parameter_type_name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ParameterInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Introspection-Library-API#class-ParameterInfo-compound">ParameterInfo</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## PropertyInfo.rogue
<a name="class-PropertyInfo-OBcompoundCB"><h3>class PropertyInfo [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( id:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, name:<a href="Core-Library-API#class-String">String</a>, type_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, is_global:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Introspection-Library-API#class-PropertyInfo-compound">PropertyInfo</a></td><td></td></tr>
<tr>
<td>get_global_property( id:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>get_property( id:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, context:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>set_global_property( id:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td>
&lt;Compiler will insert generated code here&gt;</td></tr>
<tr>
<td>set_property( id:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, context:<a href="Core-Library-API#class-Value-compound">Value</a>, new_value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>id</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_global</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get_value()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>property_type_name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;PropertyInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>get_value( context:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Introspection-Library-API#class-PropertyInfo-compound">PropertyInfo</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set_value( context:<a href="Core-Library-API#class-Value-compound">Value</a>, new_value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>set_value( new_value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
</table>


## TypeInfo.rogue
<a name="class-TypeInfo"><h3>class TypeInfo</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Introspection-Library-API#class-TypeInfoIterator-compound">TypeInfoIterator</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>class_data_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>global_methods</td><td><a href="#class-ListDataType">MethodInfo[]</a></td><td></td></tr>
<tr>
<td>global_properties</td><td><a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>methods</td><td><a href="#class-ListDataType">MethodInfo[]</a></td><td></td></tr>
<tr>
<td>module_name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>create_object()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>create_object<<$AsType>>()</td><td>$AsType</td><td></td></tr>
<tr>
<td>is_aspect()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_compound()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_enum()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_object()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_primitive()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>find_global_method( name_or_sig:<a href="Core-Library-API#class-String">String</a>, arg_count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find_global_property( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>find_method( method_list:<a href="#class-ListDataType">MethodInfo[]</a>, name_or_sig:<a href="Core-Library-API#class-String">String</a>, arg_count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find_method( name_or_sig:<a href="Core-Library-API#class-String">String</a>, arg_count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find_property( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>find_property( property_list:<a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a>, name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>instance_of( ancestor:<a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read_methods( data_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, list:<a href="#class-ListDataType">MethodInfo[]</a>, &is_global )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read_properties( data_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, list:<a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a>, &is_global )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-TypeInfoIterator-OBcompoundCB"><h3>class TypeInfoIterator [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [position=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Introspection-Library-API#class-TypeInfoIterator-compound">TypeInfoIterator</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="#class-OptionalDataType-compound">TypeInfo?</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;TypeInfoIterator&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Introspection-Library-API#class-TypeInfoIterator-compound">TypeInfoIterator</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>to<<Rogue::TypeInfo[]>>( result:<a href="#class-ListDataType">TypeInfo[]</a> )</td><td><a href="#class-ListDataType">TypeInfo[]</a></td><td></td></tr>
<tr>
<td>to_list( result:<a href="#class-ListDataType">TypeInfo[]</a> )</td><td><a href="#class-ListDataType">TypeInfo[]</a></td><td></td></tr>
</table>


