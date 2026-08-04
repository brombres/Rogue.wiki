# Android.rogue
<a name="class-Android-OBsingletonCB"><h2>class Android [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dpi()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>is&#95;tablet()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# Apple.rogue
<a name="class-Apple-OBsingletonCB"><h2>class Apple [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>application&#95;data&#95;folder()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>cache&#95;folder()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>current&#95;language&#95;code()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
E.g. "en" or "es" (not "es-MX" etc.). </td></tr>
<tr>
<td>find&#95;system&#95;folder( type:<a href="OS-Library-API#class-RogueNSSearchPathDirectory-compound">RogueNSSearchPathDirectory</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>is&#95;ios&#95;app&#95;on&#95;mac()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>open&#95;url&#95;in&#95;external&#95;browser( url:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>user&#95;data&#95;folder()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
</table>


<a name="class-RogueNSSearchPathDirectory-OBcompoundCB"><h2>class RogueNSSearchPathDirectory [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native20</td><td>RogueCNativeProperty</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="OS-Library-API#class-RogueNSSearchPathDirectory-compound">RogueNSSearchPathDirectory</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RogueNSSearchPathDirectory&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# iOS.rogue
<a name="class-iOS-OBsingletonCB"><h2>class iOS [singleton]</h2></a>

extends <a href="OS-Library-API#class-Apple-singleton">Apple</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>induce&#95;memory&#95;warning()</td><td></td><td></td></tr>
<tr>
<td>request&#95;review()</td><td></td><td></td></tr>
</table>


# MacOS.rogue
<a name="class-MacOS-OBsingletonCB"><h2>class MacOS [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decode&#95;bitmap( encoded_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>encode&#95;bitmap( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, type:<a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;bmp&#95;bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;gif&#95;bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;jpeg2000&#95;bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;jpeg&#95;bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;png&#95;bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;tiff&#95;bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


# System.rogue
<a name="class-System"><h2>class System</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>command_line_arguments</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>executable_filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>execution_start_ms</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Minus 1 so that initial time is not 0 </td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>breakpoint()</td><td></td><td></td></tr>
<tr>
<td>executable&#95;filepath()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>execution&#95;time()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Execution time in seconds. </td></tr>
<tr>
<td>execution&#95;time&#95;ms()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Execution time in milliseconds. </td></tr>
<tr>
<td>exit( [result_code=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>find&#95;executable( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">File?</a></td><td>
Returns the executable filepath of the given program or else null. Uses 'where' on Windows and 'which' on other platforms. </td></tr>
<tr>
<td>home&#95;folder()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>int&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;android()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;apple()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;cygwin()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;ios()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;linux()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;macos()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;mobile()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;native&#95;byte&#95;order&#95;low&#95;high()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
true is returned if the native byte order is low-high (0x11223344 stored as [44,33,22,11]) false is returned if the native byte order is high-low (0x11223344 stored as [11,22,33,44]) </td></tr>
<tr>
<td>is&#95;tablet()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;web()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;windows()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>open&#95;url&#95;in&#95;external&#95;browser( url:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>os()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns one of: <br>&nbsp;&nbsp;macOS<br>&nbsp;&nbsp;Windows<br>&nbsp;&nbsp;iOS<br>&nbsp;&nbsp;Android<br>&nbsp;&nbsp;Cygwin<br>&nbsp;&nbsp;Web<br>&nbsp;&nbsp;Linux (includes Unix and Posix)<br></td></tr>
<tr>
<td>preferred&#95;language&#95;codes()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Returns a list of preferred languages (e.g. "en", "pt-BR"). </td></tr>
<tr>
<td>preferred&#95;language&#95;code( [supported_languages=null:<a href="Collection-Library-API#class-String">String[]</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns the the fully qualified language code ("en-US") of the first language the system prefers that also appears in the supported_languages list (if provided). If there are no matches (or the system does not provide any language preferences) then null is returned. <br><br>'supported_languages' can include general languages such as "en" and/or specialized languages such as "en-US". </td></tr>
<tr>
<td>real&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>request&#95;gc()</td><td></td><td></td></tr>
<tr>
<td>run( command:<a href="Core-Library-API#class-String">String</a>, [with_aliases=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sleep( seconds:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td>
Suspends execution of this program for the specified number of seconds. </td></tr>
<tr>
<td>sleep&#95;ms( ms:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>sync&#95;storage()</td><td></td><td></td></tr>
<tr>
<td>ticks()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Execution time in 1/60th second ticks, +1 to avoid potential logic bugs with 0. </td></tr>
<tr>
<td>time()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>time&#95;ms()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
</table>


<a name="class-SystemEnvironment-OBsingletonCB"><h2>class SystemEnvironment [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>definitions</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
<tr>
<td>names</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>contains( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>definitions()</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>names()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>set( name:<a href="Core-Library-API#class-String">String</a>, value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Windows.rogue
<a name="class-Windows-OBsingletonCB"><h2>class Windows [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>is&#95;windows&#95;10&#95;or&#95;greater()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


