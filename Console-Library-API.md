<a name="Console"><h1>Console</h1></a>

## ANSIBitmap.rogue
<a name="class-ANSIBitmap"><h3>class ANSIBitmap</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>pixels</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( source:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, &dither )</td><td></td><td></td></tr>
<tr>
<td>display()</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>to<<Rogue::TextCanvas>>( [bg=CharacterStyle.BG_DEFAULT:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
</table>


## ANSIColor.rogue
<a name="class-ANSIColor-OBcompoundCB"><h3>class ANSIColor [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>color</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ANSIColor&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ANSIColorLookup-OBsingletonCB"><h3>class ANSIColorLookup [singleton]</h3></a>

extends <a href="Collection-Library-API#class-Byte">Byte[]</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType)</td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( color_mode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
color_mode<br>&nbsp;&nbsp;COLOR_240, COLOR_16, GRAY_24, or GRAY_4<br>&nbsp;&nbsp;Windows is limited to COLOR_16 and GRAY_4<br></td></tr>
</table>


<a name="class-ANSIColors-OBsingletonCB"><h3>class ANSIColors [singleton]</h3></a>

extends <a href="#class-ListDataType">ANSIColor[]</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>BLACK</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>BLUE</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>CYAN</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_BLUE</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_CYAN</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_GRAY</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_GREEN</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_PURPLE</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_RED</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_YELLOW</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td>
Used by native code to determine sizeof($DataType)</td></tr>
<tr>
<td>GREEN</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>LIGHT_GRAY</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>PURPLE</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>RED</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>WHITE</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>YELLOW</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
</table>


## ANSIRGB.rogue
<a name="class-ANSIRGB-OBcompoundCB"><h3>class ANSIRGB [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>create( red:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, green:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, blue:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>blue</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>green</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>red</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::ANSIColor>>()</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ANSIRGB&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator*( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a> )</td><td><a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a> )</td><td><a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## CommandLineParser.rogue
<a name="class-CommandLineParser"><h3>class CommandLineParser</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>allow_batching</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Allows -abc to represent -a -b -c</td></tr>
<tr>
<td>arg</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>arg_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;String&gt;&gt;</a></td><td></td></tr>
<tr>
<td>command</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>cur_group</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>ddash_disables</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Allows -- to turn off further option parsing</td></tr>
<tr>
<td>defaults</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>handlers</td><td><a href="#class-TableKeyTypeValueType">[String:(Function(CommandLineParser))]</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>options</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>unknown_handler</td><td>Function(CommandLineParser)</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>alias( from_name:<a href="Core-Library-API#class-String">String</a>, to_name:<a href="Core-Library-API#class-String">String</a>, &require_value )</td><td></td><td></td></tr>
<tr>
<td>group( new_group_option:<a href="Core-Library-API#class-String">String</a>, new_group_name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td>
Changes the group that subsequent args are collected under</td></tr>
<tr>
<td>on_unknown( unknown_handler:Function(CommandLineParser) )</td><td></td><td></td></tr>
<tr>
<td>on_unknown( usage_callback:Function() )</td><td></td><td></td></tr>
<tr>
<td>option( name:<a href="Core-Library-API#class-String">String</a>, &require_value, &optional, &multi, default:<a href="Core-Library-API#class-Value-compound">Value</a>, &alias=null, &aliases=null )</td><td></td><td></td></tr>
<tr>
<td>option( name:<a href="Core-Library-API#class-String">String</a>, handler:Function(CommandLineParser), &alias=null, &aliases=null, &require_value )</td><td></td><td></td></tr>
<tr>
<td>parse( args:<a href="Collection-Library-API#class-String">String[]</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>_extract_name( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>_handle( arg:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UnexpectedValueError"><h3>class UnexpectedValueError</h3></a>

extends <a href="Core-Library-API#class-Error">Error</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UnrecognizedOptionError"><h3>class UnrecognizedOptionError</h3></a>

extends <a href="Core-Library-API#class-Error">Error</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ValueExpectedError"><h3>class ValueExpectedError</h3></a>

extends <a href="Core-Library-API#class-Error">Error</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## Console.rogue
<a name="class-Console-OBsingletonCB"><h3>class Console [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>, <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">class BufferedPrintWriter<<$buffer>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cursor</td><td><a href="Console-Library-API#class-ConsoleCursor-compound">ConsoleCursor</a></td><td></td></tr>
<tr>
<td>decode_utf8</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>force_input_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Set to true to force input blocking in Immediate Mode (can set to false after input).In Standard Mode input blocking is always used.</td></tr>
<tr>
<td>immediate_mode</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Set to 'true' to turn off echo and line buffering and to turn on mouse events</td></tr>
<tr>
<td>input_buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>is_end_of_input</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Can be set after has_another() returns false in standard line-buffered input mode.Call reset_input to re-enable input.</td></tr>
<tr>
<td>mode</td><td><a href="Console-Library-API#class-ConsoleMode">ConsoleMode</a></td><td>
StandardConsoleMode || ImmediateConsoleMode</td></tr>
<tr>
<td>next_input_character</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>output_buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>windows_in_quick_edit_mode</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>_input_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>error()</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_another_event()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>mode()</td><td><a href="Console-Library-API#class-ConsoleMode">ConsoleMode</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Console-Library-API#class-Console-singleton">Console</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read_line()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>reset_input()</td><td></td><td>
Allows stdin to be read again after a CTRL+D</td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Character[]>>()</td><td><a href="#class-ListDataType">Character[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>width()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clear( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>clear_to_eol( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>input( prompt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns null on End-Of-Input</td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>read( buffer:<a href="#class-ListDataType">Character[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_cursor( position:(x:Int32,y:Int32), [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set_cursor( x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set_immediate_mode( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td>
setting==true: turn off echo and line buffer, turn on mouse events.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Must call has_another_event / read_event / peek_event<br></td></tr>
<tr>
<td>set_indent( new_indent:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>_fill_input_buffer( [minimum=1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## ConsoleCursor.rogue
<a name="class-ConsoleCursor-OBcompoundCB"><h3>class ConsoleCursor [compound]</h3></a>


API<br>&nbsp;&nbsp;Console.cursor = (x,y)  # (0,0) is top-left<br>&nbsp;&nbsp;Console.cursor += (delta_x,delta_y)<br>&nbsp;&nbsp;Console.cursor.save_position<br>&nbsp;&nbsp;Console.cursor.restore_position<br>&nbsp;&nbsp;Console.cursor.hide<br>&nbsp;&nbsp;Console.cursor.show<br>
#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cursor_hidden</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ConsoleCursor&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hide( [setting=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>operator+=( delta:(x:Int32,y:Int32), [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-ConsoleCursor-compound">ConsoleCursor</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>restore_position( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>save_position( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>show( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
</table>


## ConsoleErrorPrinter.rogue
<a name="class-ConsoleErrorPrinter"><h3>class ConsoleErrorPrinter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">class BufferedPrintWriter<<$buffer>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>output_buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set_indent( new_indent:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## ConsoleEvent.rogue
<a name="class-ConsoleEvent-OBcompoundCB"><h3>class ConsoleEvent [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( type:<a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a>, x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>type</td><td><a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
<tr>
<td>x</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>is_character()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pointer_press()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pointer_press_left()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pointer_press_right()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pointer_release()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_scroll_down()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_scroll_up()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ConsoleEvent&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unicode()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="enum-ConsoleEventType"><h3>enum ConsoleEventType</h3></a>


#### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>CHARACTER</td><td>0</td><td></td></tr>
<tr>
<td>POINTER_PRESS_LEFT</td><td>1</td><td></td></tr>
<tr>
<td>POINTER_PRESS_RIGHT</td><td>2</td><td></td></tr>
<tr>
<td>POINTER_RELEASE</td><td>3</td><td></td></tr>
<tr>
<td>POINTER_MOVE</td><td>4</td><td></td></tr>
<tr>
<td>SCROLL_UP</td><td>5</td><td></td></tr>
<tr>
<td>SCROLL_DOWN</td><td>6</td><td></td></tr>
</table>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">ConsoleEventType[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="enum-UnixConsoleMouseEventType"><h3>enum UnixConsoleMouseEventType</h3></a>


#### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>PRESS_LEFT</td><td>32</td><td></td></tr>
<tr>
<td>PRESS_RIGHT</td><td>34</td><td></td></tr>
<tr>
<td>RELEASE</td><td>35</td><td></td></tr>
<tr>
<td>DRAG_LEFT</td><td>64</td><td></td></tr>
<tr>
<td>DRAG_RIGHT</td><td>66</td><td></td></tr>
<tr>
<td>MOVE</td><td>67</td><td></td></tr>
<tr>
<td>SCROLL_UP</td><td>96</td><td></td></tr>
<tr>
<td>SCROLL_DOWN</td><td>97</td><td></td></tr>
</table>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">UnixConsoleMouseEventType[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## ConsoleMode.rogue
<a name="class-ConsoleMode"><h3>class ConsoleMode</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>configured_on_exit</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_another_event()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>_on_enter()</td><td></td><td></td></tr>
<tr>
<td>_on_exit()</td><td></td><td></td></tr>
</table>


<a name="class-ImmediateConsoleMode"><h3>class ImmediateConsoleMode</h3></a>

extends <a href="Console-Library-API#class-ConsoleMode">ConsoleMode</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>decode_utf8</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>events</td><td><a href="#class-ListDataType">ConsoleEvent[]</a></td><td>
All keyboard and mouse events get turned into ConsoleEvents and queued here</td></tr>
<tr>
<td>windows_button_state</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>windows_last_press_type</td><td><a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td>
Turn off blocking and line buffering</td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Only reports on character input events, ignoring pointer events.Use has_another_event() instead to check for either kind of event.</td></tr>
<tr>
<td>has_another_event()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>_fill_event_queue()</td><td></td><td></td></tr>
<tr>
<td>_fill_event_queue_unix()</td><td></td><td></td></tr>
<tr>
<td>_fill_event_queue_unix_process_next()</td><td></td><td></td></tr>
<tr>
<td>_fill_event_queue_windows()</td><td></td><td>
Used only for Windows and only in immediate mode</td></tr>
<tr>
<td>_fill_event_queue_windows_process_next()</td><td></td><td></td></tr>
<tr>
<td>_on_exit()</td><td></td><td>
Disable mouse events</td></tr>
<tr>
<td>_fill_event_queue_windows_process_next( record:<a href="Console-Library-API#class-WindowsInputRecord-compound">WindowsInputRecord</a> )</td><td></td><td></td></tr>
</table>


<a name="class-StandardConsoleMode"><h3>class StandardConsoleMode</h3></a>

extends <a href="Console-Library-API#class-ConsoleMode">ConsoleMode</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next_input_character</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_another_event()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read_event()</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
</table>


<a name="class-WindowsInputRecord-OBcompoundCB"><h3>class WindowsInputRecord [compound]</h3></a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;WindowsInputRecord&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-WindowsInputRecord-compound">WindowsInputRecord</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## ConsoleStyle.rogue
<a name="class-ConsoleStyle-OBsingletonCB"><h3>class ConsoleStyle [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


USAGE<br>&nbsp;&nbsp;ConsoleStyle.set&lt;&lt;FG_WHITE&gt;&gt;<br>&nbsp;&nbsp;ConsoleStyle.set&lt;&lt;BG_RED&gt;&gt;<br>&nbsp;&nbsp;println "Hello World!"<br>&nbsp;&nbsp;ConsoleStyle.set&lt;&lt;RESET&gt;&gt;<br><br>OR<br>&nbsp;&nbsp;ConsoleStyle.set( ConsoleStyle.FG_WHITE )<br>&nbsp;&nbsp;...<br>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>BG_BLACK</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_BLUE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_CYAN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_DARK_GRAY</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_DEFAULT</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_GREEN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_BLUE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_CYAN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_GRAY</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_GREEN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_MAGENTA</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_RED</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_YELLOW</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_MAGENTA</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_RED</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_WHITE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BG_YELLOW</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BLINK</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BLINK_OFF</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BOLD</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>BOLD_OFF</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>DIM</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>DIM_OFF</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_BLACK</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_BLUE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_CYAN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_DARK_GRAY</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_DEFAULT</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_GREEN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_BLUE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_CYAN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_GRAY</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_GREEN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_MAGENTA</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_RED</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_YELLOW</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_MAGENTA</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_RED</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_WHITE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>FG_YELLOW</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>HIDDEN</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>HIDDEN_OFF</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>INVERSE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>INVERSE_OFF</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>RESET</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>UNDERLINE</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>UNDERLINE_OFF</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>bg_color( bg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
24-bit truecolor mode</td></tr>
<tr>
<td>bg_color( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
256 color mode; index is 0..255</td></tr>
<tr>
<td>colors( fg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>fg_color( fg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
24-bit truecolor mode</td></tr>
<tr>
<td>fg_color( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
256 color mode; index is 0..255</td></tr>
<tr>
<td>reset( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set( code:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set<<$CODE>>( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>string( code:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns the full escape sequence activating the given code.Example: println ConsoleStyle.string(ConsoleStyle.BG_BLUE)</td></tr>
</table>


## ConsoleUI.rogue
<a name="class-ConsoleUI"><h3>class ConsoleUI</h3></a>

extends <a href="UI-Library-API#class-UI">UI</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bold_font</td><td><a href="Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
<tr>
<td>inverse_font</td><td><a href="Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
<tr>
<td>underline_font</td><td><a href="Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>button_pressed</td><td><a href="#class-ListDataType">Logical[]</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>default_font</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>dirty_region_tracker</td><td><a href="UI-Library-API#class-DirtyRegionTracker">DirtyRegionTracker</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>is_running</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keep_active_timer</td><td><a href="Utility-Library-API#class-Timer">Timer</a></td><td></td></tr>
<tr>
<td>keyboard_focus</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking</td></tr>
<tr>
<td>last_update_ms</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>max_event_window_ms</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>max_events_processed</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>mouse_position</td><td><a href="#class-OptionalDataType-compound">IntXY?</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>pointer_focus</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>update_timer</td><td><a href="Utility-Library-API#class-Timer">Timer</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>default_font()</td><td><a href="Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
<tr>
<td>drag_threshold()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>on_draw()</td><td></td><td></td></tr>
<tr>
<td>on_resize()</td><td></td><td></td></tr>
<tr>
<td>on_update()</td><td></td><td></td></tr>
<tr>
<td>run()</td><td></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( type:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, e:<a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a> )</td><td></td><td>
Only called when e is a pointer or scroll event</td></tr>
<tr>
<td>keep_active( seconds:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>send_release_event( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, event:<a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>set_clip( clip:<a href="#class-OptionalDataType-compound">IntBox?</a> )</td><td></td><td></td></tr>
</table>


## ConsoleUICanvas.rogue
<a name="class-ConsoleUICanvas-OBsingletonCB"><h3>class ConsoleUICanvas [singleton]</h3></a>

extends <a href="Console-Library-API#class-TextCanvas">TextCanvas</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>autoscroll</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="#class-ListDataType">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>cursor</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>displayed</td><td><a href="#class-ListDataType">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>style</td><td><a href="Console-Library-API#class-CurrentCharacterStyle">CurrentCharacterStyle</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_is_flushing</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## ConsoleUIFont.rogue
<a name="class-ConsoleUIFont-OBsingletonCB"><h3>class ConsoleUIFont [singleton]</h3></a>

extends <a href="UI-Library-API#class-UIFont">UIFont</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bg_color</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>color</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>is_bold</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_inverse</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_underline</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>measure( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>set_bold( is_bold:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_inverse( is_inverse:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_underline( is_underline:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
</table>


## TextCanvas.rogue
<a name="class-CharacterStyle-OBcompoundCB"><h3>class CharacterStyle [compound]</h3></a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bg_colors</td><td><a href="#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>fg_colors</td><td><a href="#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>is_truecolor_supported</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( flags:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [fg=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>], [bg=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bg</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>fg</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>flags</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;CharacterStyle&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>apply( new_style:<a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a>, [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>bg( bg:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>bg( color:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>colors( fg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>fg( color:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>fg( fg:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>operator+( flag:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>operator-( flag:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-CurrentCharacterStyle"><h3>class CurrentCharacterStyle</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>current</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bg_black()</td><td></td><td></td></tr>
<tr>
<td>bg_blue()</td><td></td><td></td></tr>
<tr>
<td>bg_cyan()</td><td></td><td></td></tr>
<tr>
<td>bg_dark_gray()</td><td></td><td></td></tr>
<tr>
<td>bg_default()</td><td></td><td></td></tr>
<tr>
<td>bg_green()</td><td></td><td></td></tr>
<tr>
<td>bg_light_blue()</td><td></td><td></td></tr>
<tr>
<td>bg_light_cyan()</td><td></td><td></td></tr>
<tr>
<td>bg_light_gray()</td><td></td><td></td></tr>
<tr>
<td>bg_light_green()</td><td></td><td></td></tr>
<tr>
<td>bg_light_magenta()</td><td></td><td></td></tr>
<tr>
<td>bg_light_red()</td><td></td><td></td></tr>
<tr>
<td>bg_light_yellow()</td><td></td><td></td></tr>
<tr>
<td>bg_magenta()</td><td></td><td></td></tr>
<tr>
<td>bg_red()</td><td></td><td></td></tr>
<tr>
<td>bg_white()</td><td></td><td></td></tr>
<tr>
<td>bg_yellow()</td><td></td><td></td></tr>
<tr>
<td>blink()</td><td></td><td></td></tr>
<tr>
<td>blink_off()</td><td></td><td></td></tr>
<tr>
<td>bold()</td><td></td><td></td></tr>
<tr>
<td>bold_off()</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>dim()</td><td></td><td></td></tr>
<tr>
<td>dim_off()</td><td></td><td></td></tr>
<tr>
<td>fg_black()</td><td></td><td></td></tr>
<tr>
<td>fg_blue()</td><td></td><td></td></tr>
<tr>
<td>fg_cyan()</td><td></td><td></td></tr>
<tr>
<td>fg_dark_gray()</td><td></td><td></td></tr>
<tr>
<td>fg_default()</td><td></td><td></td></tr>
<tr>
<td>fg_green()</td><td></td><td></td></tr>
<tr>
<td>fg_light_blue()</td><td></td><td></td></tr>
<tr>
<td>fg_light_cyan()</td><td></td><td></td></tr>
<tr>
<td>fg_light_gray()</td><td></td><td></td></tr>
<tr>
<td>fg_light_green()</td><td></td><td></td></tr>
<tr>
<td>fg_light_magenta()</td><td></td><td></td></tr>
<tr>
<td>fg_light_red()</td><td></td><td></td></tr>
<tr>
<td>fg_light_yellow()</td><td></td><td></td></tr>
<tr>
<td>fg_magenta()</td><td></td><td></td></tr>
<tr>
<td>fg_red()</td><td></td><td></td></tr>
<tr>
<td>fg_white()</td><td></td><td></td></tr>
<tr>
<td>fg_yellow()</td><td></td><td></td></tr>
<tr>
<td>hidden()</td><td></td><td></td></tr>
<tr>
<td>hidden_off()</td><td></td><td></td></tr>
<tr>
<td>inverse()</td><td></td><td></td></tr>
<tr>
<td>inverse_off()</td><td></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>underline()</td><td></td><td></td></tr>
<tr>
<td>underline_off()</td><td></td><td></td></tr>
<tr>
<td>bg( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>bg( color:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>colors( fg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>fg( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>fg( color:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-StyledCharacter-OBcompoundCB"><h3>class StyledCharacter [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [value=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>], [style=CharacterStyle.NONE:<a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a>] )</td><td><a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Character-primitive">Character</a>, fg:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>style</td><td><a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;StyledCharacter&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-TextCanvas"><h3>class TextCanvas</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">class BufferedPrintWriter<<$buffer>> [aspect]</a>
A 2D canvas of styled console text.
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>autoscroll</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="#class-ListDataType">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>cursor</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>displayed</td><td><a href="#class-ListDataType">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>style</td><td><a href="Console-Library-API#class-CurrentCharacterStyle">CurrentCharacterStyle</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_is_flushing</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( content:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( lines:<a href="Collection-Library-API#class-String">String[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [fill=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, buffer:<a href="#class-ListDataType">StyledCharacter[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, content:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, fill:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>invalidate()</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>rotated_180()</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>style()</td><td><a href="Console-Library-API#class-CurrentCharacterStyle">CurrentCharacterStyle</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clear( [fill=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td></td><td></td></tr>
<tr>
<td>clear( fill:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>crop( left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>crop( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>display( [output=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
Prints to the standard output or a specified PrintWriter.</td></tr>
<tr>
<td>display( x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
(0,0) is the top-left corner of the console</td></tr>
<tr>
<td>display( xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, ch:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td>
Pattern: "ABCDEFGHI" where:<br>&nbsp;&nbsp;ABC<br>&nbsp;&nbsp;D F<br>&nbsp;&nbsp;GHI<br>Example:<br>&nbsp;&nbsp;ABBBBC<br>&nbsp;&nbsp;D    F<br>&nbsp;&nbsp;D    F<br>&nbsp;&nbsp;GHHHHI<br></td></tr>
<tr>
<td>draw( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( src:<a href="Console-Library-API#class-TextCanvas">TextCanvas</a>, x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( src:<a href="Console-Library-API#class-TextCanvas">TextCanvas</a>, xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text_image:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [position=IntXY.zero:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>] )</td><td></td><td></td></tr>
<tr>
<td>expand( left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>expand( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, ch:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td>
Pattern: "ABCDEFGHI" where:<br>&nbsp;&nbsp;ABC<br>&nbsp;&nbsp;DEF<br>&nbsp;&nbsp;GHI<br>Example:<br>&nbsp;&nbsp;ABBBBC<br>&nbsp;&nbsp;DEEEEF<br>&nbsp;&nbsp;DEEEEF<br>&nbsp;&nbsp;GHHHHI<br></td></tr>
<tr>
<td>fill( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( ch:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>flipped( &h, &v )</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>get( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>get( xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>invalidate( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>pixellated( [style=CharacterStyle.NONE:<a href="Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a>] )</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td>
"Pixellates" non-space characters in this TextCanvas into quarter block characters.The height of the resulting TextCanvas is half what it originally was.See also: Console/ANSIBitmap.rogue<br><br>Example:<br>&nbsp;&nbsp;uses Console/TextCanvas<br>&nbsp;&nbsp;local st = @|######<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#     #   ####    ####   #    #  ######<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#     #  #    #  #    #  #    #  #<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|######   #    #  #       #    #  #####<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#   #    #    #  #  ###  #    #  #<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#    #   #    #  #    #  #    #  #<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#     #   ####    ####    ####   ######<br><br>&nbsp;&nbsp;println TextCanvas( st.split('\n') ).pixellated<br><br>Output:<br><br>&nbsp;&nbsp;█▀▀▀▀▀▄   ▄▄▄▄    ▄▄▄▄   ▄    ▄  ▄▄▄▄▄▄<br>&nbsp;&nbsp;█▄▄▄▄▄▀  █    █  █    ▀  █    █  █▄▄▄▄<br>&nbsp;&nbsp;█   ▀▄   █    █  █  ▀▀█  █    █  █<br>&nbsp;&nbsp;▀     ▀   ▀▀▀▀    ▀▀▀▀    ▀▀▀▀   ▀▀▀▀▀▀<br></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>rotated_90( &cw, &ccw )</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>set( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>set( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, ch:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>set( xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>set( xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, ch:<a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>set_clip( new_clip:<a href="#class-OptionalDataType-compound">IntBox?</a> )</td><td></td><td></td></tr>
<tr>
<td>set_cursor( new_pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_indent( new_indent:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>shift( dx:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dy:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [fill_ch=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td></td><td></td></tr>
</table>


