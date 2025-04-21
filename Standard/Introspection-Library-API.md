# MethodInfo.rogue
<a name="class-MethodInfo"><h2>class MethodInfo</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>method_table</td><td><a href="Standard/Collection-Library-API#class-MethodInfo">MethodInfo[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call&#95;global&#95;method( call_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, fnptr:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, args:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td>
args <br>&nbsp;&nbsp;A single arg, a @[list], or 'undefined'.<br></td></tr>
<tr>
<td>call&#95;object&#95;method( call_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, fnptr:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, context:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>, args:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td>
context <br>&nbsp;&nbsp;The context object to call the method on.<br><br>args <br>&nbsp;&nbsp;A single arg, a @[list], or 'undefined'.<br></td></tr>
<tr>
<td>create( method_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, [is_global=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>init&#95;class()</td><td></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>attributes</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>call_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_global</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>method_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parameters</td><td><a href="Standard/Collection-Library-API#class-ParameterInfo">ParameterInfo[]</a></td><td></td></tr>
<tr>
<td>return_type_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>signature</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_context_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>call( [context_or_args=undefined:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td>
Call this global or object method. <br><br>context_or_args <br>&nbsp;&nbsp;Global methods: a single arg, a @[list], or 'undefined'.<br>&nbsp;&nbsp;Object methods: call context<br></td></tr>
<tr>
<td>call( context:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>, args:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td>
Call this object method. <br><br>context <br>&nbsp;&nbsp;The context object to call the method on.<br><br>args <br>&nbsp;&nbsp;A single arg, a @[list], or 'undefined'.<br></td></tr>
<tr>
<td>return&#95;type()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;context()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-ParameterInfo-OBcompoundCB"><h2>class ParameterInfo [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a>, type_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Introspection-Library-API#class-ParameterInfo-compound">ParameterInfo</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Introspection-Library-API#class-ParameterInfo-compound">ParameterInfo</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>parameter&#95;library&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parameter&#95;type&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ParameterInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# PropertyInfo.rogue
<a name="class-PropertyInfo-OBcompoundCB"><h2>class PropertyInfo [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, name:<a href="Standard/Core-Library-API#class-String">String</a>, type_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, is_global:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Standard/Introspection-Library-API#class-PropertyInfo-compound">PropertyInfo</a></td><td></td></tr>
<tr>
<td>get&#95;global&#95;property( id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>get&#95;property( id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, context:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>set&#95;global&#95;property( id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, new_value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td>
&lt;Compiler will insert generated code here&gt; </td></tr>
<tr>
<td>set&#95;property( id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, context:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>, new_value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td>
&lt;Compiler will insert generated code here&gt; </td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_global</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get&#95;value()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>get&#95;value( context:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Introspection-Library-API#class-PropertyInfo-compound">PropertyInfo</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>property&#95;type&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>set&#95;value( context:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>, new_value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;value( new_value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;PropertyInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# TypeInfo.rogue
<a name="class-TypeInfo"><h2>class TypeInfo</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfoIterator-compound">TypeInfoIterator</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>attributes</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>class_data_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>global_methods</td><td><a href="Standard/Collection-Library-API#class-MethodInfo">MethodInfo[]</a></td><td></td></tr>
<tr>
<td>global_properties</td><td><a href="Standard/Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>library_context</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>methods</td><td><a href="Standard/Collection-Library-API#class-MethodInfo">MethodInfo[]</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a></td><td></td></tr>
<tr>
<td>scoped_name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>base&#95;class()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>base&#95;type&#95;count()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>base&#95;type( i:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>create&#95;object()</td><td><a href="Standard/Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>create&#95;object&lt;&lt;$AsType&gt;&gt;()</td><td>$AsType</td><td></td></tr>
<tr>
<td>find&#95;global&#95;method( name_or_sig:<a href="Standard/Core-Library-API#class-String">String</a>, [arg_count=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Standard/Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find&#95;global&#95;property( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>find&#95;method( method_list:<a href="Standard/Collection-Library-API#class-MethodInfo">MethodInfo[]</a>, name_or_sig:<a href="Standard/Core-Library-API#class-String">String</a>, [arg_count=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Standard/Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find&#95;method( name_or_sig:<a href="Standard/Core-Library-API#class-String">String</a>, [arg_count=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Standard/Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find&#95;property( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>find&#95;property( property_list:<a href="Standard/Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a>, name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>instance&#95;of( ancestor:<a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;aspect()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;compound()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;enum()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;object()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;primitive()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;singleton()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>scoped&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>set&#95;singleton( new_value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>singleton()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-TypeInfoIterator-OBcompoundCB"><h2>class TypeInfoIterator [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [position=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Introspection-Library-API#class-TypeInfoIterator-compound">TypeInfoIterator</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Introspection-Library-API#class-TypeInfoIterator-compound">TypeInfoIterator</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">TypeInfo?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TypeInfoIterator&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;TypeInfo[]&gt;&gt;( [result=null:<a href="Standard/Collection-Library-API#class-TypeInfo">TypeInfo[]</a>] )</td><td><a href="Standard/Collection-Library-API#class-TypeInfo">TypeInfo[]</a></td><td></td></tr>
<tr>
<td>to&#95;list( [result=null:<a href="Standard/Collection-Library-API#class-TypeInfo">TypeInfo[]</a>] )</td><td><a href="Standard/Collection-Library-API#class-TypeInfo">TypeInfo[]</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


