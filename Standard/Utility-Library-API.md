# Clipboard.rogue
<a name="class-Clipboard-OBsingletonCB"><h2>class Clipboard [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bitmap()</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>set&#95;bitmap( bitmap:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td></td><td></td></tr>
</table>


<a name="class-LinuxClipboard-OBsingletonCB"><h2>class LinuxClipboard [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
Implemented with assistance from: - https://stackoverflow.com/a/27995840/135791 - https://stackoverflow.com/questions/18695934/error-cant-open-display-null-when-using-xclip-to-copy-ssh-public-key - https://emacs.stackexchange.com/questions/39019/xclip-hangs-shell-command 
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bitmap( [type="png":<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>set&#95;bitmap( bitmap:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td></td><td></td></tr>
<tr>
<td>temp&#95;file( [extension="png":<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
</table>


<a name="class-MacOSClipboard-OBsingletonCB"><h2>class MacOSClipboard [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bitmap()</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>set&#95;bitmap( bitmap:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td></td><td></td></tr>
</table>


<a name="class-WindowsClipboard-OBsingletonCB"><h2>class WindowsClipboard [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bitmap( [existing_bitmap=null:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a>] )</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>open()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set&#95;bitmap( bitmap:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td></td><td>
Adapted from https://stackoverflow.com/a/66401824/135791 </td></tr>
</table>


# Epilog.rogue
<a name="class-Epilog-OBsingletonCB"><h2>class Epilog [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="Standard/IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Description
Epilog is a PrintWriter log that stores all output in memory or in a file, optionally echoing to standard output. If the output is not stored to a file then all collected output is printed on program termination (including CTRL+C but not including an uncaught exception). <br><br>USAGE <br>&nbsp;&nbsp;uses Utility/Epilog<br>&nbsp;&nbsp;...<br>&nbsp;&nbsp;Epilog.configure( File("Log.txt"), &amp;echo )  # optional<br>&nbsp;&nbsp;...<br>&nbsp;&nbsp;Epilog.println "XYZ"<br>&nbsp;&nbsp;...<br>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>echo</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>file</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">File?</a></td><td></td></tr>
<tr>
<td>history</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>writer</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>configure( [file=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">File?</a>], [echo=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>on&#95;finish()</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;indent( new_indent:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


# Expression.rogue
<a name="class-AddExpression"><h2>class AddExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-BinaryExpression">BinaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-BinaryExpression"><h2>class BinaryExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-Expression">Expression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( left:<a href="Standard/Utility-Library-API#class-Expression">Expression</a>, right:<a href="Standard/Utility-Library-API#class-Expression">Expression</a> )</td><td></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-DivideExpression"><h2>class DivideExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-BinaryExpression">BinaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Expression"><h2>class Expression</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>parse( command:<a href="Standard/Core-Library-API#class-String">String</a>, [id_lookup=null:Function(String)-&gt;Expression] )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ExpressionParser-OBsingletonCB"><h2>class ExpressionParser [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>id_lookup</td><td>Function(String)-&gt;Expression</td><td></td></tr>
<tr>
<td>scanner</td><td><a href="Standard/IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>symbols</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>token_reader</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>tokens</td><td><a href="Standard/Collection-Library-API#class-Variant">Variant[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>consume( symbol:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>must&#95;consume( symbol:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>next&#95;is&#95;identifier()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;number()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>parse&#95;add&#95;sub()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;expression()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;mul&#95;div&#95;mod()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;post&#95;unary()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;pow()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;pre&#95;unary()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;term()</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse( command:<a href="Standard/Core-Library-API#class-String">String</a>, [id_lookup=null:Function(String)-&gt;Expression] )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;add&#95;sub( left:<a href="Standard/Utility-Library-API#class-Expression">Expression</a> )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;identifier( id:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;mul&#95;div&#95;mod( left:<a href="Standard/Utility-Library-API#class-Expression">Expression</a> )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;post&#95;unary( operand:<a href="Standard/Utility-Library-API#class-Expression">Expression</a> )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>parse&#95;pow( left:<a href="Standard/Utility-Library-API#class-Expression">Expression</a> )</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>scan&#95;identifier()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan&#95;number()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>tokenize()</td><td></td><td></td></tr>
<tr>
<td>tokenize&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ModuloExpression"><h2>class ModuloExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-BinaryExpression">BinaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-MultiplyExpression"><h2>class MultiplyExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-BinaryExpression">BinaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-NegateExpression"><h2>class NegateExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-UnaryExpression">UnaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-NumberExpression"><h2>class NumberExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-Expression">Expression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-PowerExpression"><h2>class PowerExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-BinaryExpression">BinaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-SubtractExpression"><h2>class SubtractExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-BinaryExpression">BinaryExpression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>left</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-UnaryExpression"><h2>class UnaryExpression</h2></a>

extends <a href="Standard/Utility-Library-API#class-Expression">Expression</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="Standard/Utility-Library-API#class-Expression">Expression</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="Standard/Utility-Library-API#class-Expression">Expression</a> )</td><td></td><td></td></tr>
<tr>
<td>symbol()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# FilePatcher.rogue
<a name="class-FileDiff"><h2>class FileDiff</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>hunks</td><td><a href="Standard/Collection-Library-API#class-FileDiffHunk">FileDiffHunk[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( diff:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>apply( lines:<a href="Standard/Collection-Library-API#class-String">String[]</a> )</td><td></td><td></td></tr>
</table>


<a name="class-FileDiffAddLine"><h2>class FileDiffAddLine</h2></a>

extends <a href="Standard/Utility-Library-API#class-FileDiffLine">FileDiffLine</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>apply( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, line_rewriter:<a href="Standard/Collection-Library-API#class-ListRewriterObjectDataType">ListRewriterObject&lt;&lt;String&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-FileDiffContextLine"><h2>class FileDiffContextLine</h2></a>

extends <a href="Standard/Utility-Library-API#class-FileDiffLine">FileDiffLine</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>apply( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, line_rewriter:<a href="Standard/Collection-Library-API#class-ListRewriterObjectDataType">ListRewriterObject&lt;&lt;String&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-FileDiffHunk"><h2>class FileDiffHunk</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>first_line_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>last_line_index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>lines</td><td><a href="Standard/Collection-Library-API#class-FileDiffLine">FileDiffLine[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( first_line_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>contains( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-FileDiffLine"><h2>class FileDiffLine</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>apply( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, line_rewriter:<a href="Standard/Collection-Library-API#class-ListRewriterObjectDataType">ListRewriterObject&lt;&lt;String&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-FileDiffRemoveLine"><h2>class FileDiffRemoveLine</h2></a>

extends <a href="Standard/Utility-Library-API#class-FileDiffLine">FileDiffLine</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>apply( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, line_rewriter:<a href="Standard/Collection-Library-API#class-ListRewriterObjectDataType">ListRewriterObject&lt;&lt;String&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-FilePatcher"><h2>class FilePatcher</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>file</td><td><a href="Standard/FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>is_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lines</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>add( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>apply( diff:<a href="Standard/Utility-Library-API#class-FileDiff">FileDiff</a> )</td><td></td><td></td></tr>
<tr>
<td>contains( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>delete( line_index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>insert( text:<a href="Standard/Core-Library-API#class-String">String</a>, [before_index=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>is&#95;empty()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>locate( text:<a href="Standard/Core-Library-API#class-String">String</a>, [i1=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate&#95;last( text:<a href="Standard/Core-Library-API#class-String">String</a>, [i1=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate&#95;last&#95;pattern( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate&#95;pattern( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>replace( old_string:<a href="Standard/Core-Library-API#class-String">String</a>, new_string:<a href="Standard/Core-Library-API#class-String">String</a>, &first, &last )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>replace&#95;line( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, new_text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>replace&#95;line( old_line_pattern:<a href="Standard/Core-Library-API#class-String">String</a>, new_line:<a href="Standard/Core-Library-API#class-String">String</a>, &all )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>save( [new_file=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">File?</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# GitIgnorePatcher.rogue
<a name="class-GitIgnoreLine"><h2>class GitIgnoreLine</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_new</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="Standard/Core-Library-API#class-String">String</a>, [is_new=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
</table>


<a name="class-GitIgnorePatcher"><h2>class GitIgnorePatcher</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>file</td><td><a href="Standard/FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>is_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>sections</td><td><a href="Standard/Collection-Library-API#class-TableKeyTypeValueType">[String:GitIgnoreSection]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>add( section_name:<a href="Standard/Core-Library-API#class-String">String</a>, pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false if all lines in 'pattern' are already in the .gitignore </td></tr>
<tr>
<td>add( section_name:<a href="Standard/Core-Library-API#class-String">String</a>, patterns:<a href="Standard/Collection-Library-API#class-String">String[]</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;new&#95;entries( [prefix="":<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td></td><td></td></tr>
<tr>
<td>remove( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false if the .gitfile did not contain the pattern. </td></tr>
<tr>
<td>save( [save_as=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">File?</a>], &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false on error. </td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-GitIgnoreSection"><h2>class GitIgnoreSection</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_new</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lines</td><td><a href="Standard/Collection-Library-API#class-GitIgnoreLine">GitIgnoreLine[]</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>removals</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Standard/Core-Library-API#class-String">String</a>, [is_new=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>add( pattern:<a href="Standard/Core-Library-API#class-String">String</a>, &is_new )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false if pattern is already present. </td></tr>
<tr>
<td>contains( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;modified()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print( builder:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>print&#95;new&#95;entries( prefix:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>remove( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# GitRepo.rogue
<a name="class-GitRepo-OBcompoundCB"><h2>class GitRepo [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
A simple wrapper for command-line Git. Git must be installed separately. <br><br>EXAMPLE <br><br>&nbsp;&nbsp;uses Utility/GitRepo<br><br>&nbsp;&nbsp;local repo = GitRepo( "https://github.com/brombres/LSPath.git", File("LSPath") )<br>&nbsp;&nbsp;if (repo.exists)<br>&nbsp;&nbsp;&nbsp;&nbsp;if (not repo.has&#95;local&#95;changes and repo.has&#95;remote&#95;changes)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;repo.pull( &amp;verbose )<br>&nbsp;&nbsp;&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;else<br>&nbsp;&nbsp;&nbsp;&nbsp;repo.clone( &amp;verbose )<br>&nbsp;&nbsp;endIf<br><br>&nbsp;&nbsp;@trace repo.branches<br><br>&nbsp;&nbsp;if (not repo.local&#95;branch&#95;exists("test&#95;branch&#95;1"))<br>&nbsp;&nbsp;&nbsp;&nbsp;repo.create&#95;branch( "test&#95;branch&#95;1", &amp;verbose )<br>&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;repo.checkout( "test&#95;branch&#95;1", &amp;verbose )<br><br>&nbsp;&nbsp;repo.checkout( "test&#95;branch&#95;2", &amp;create&#95;branch, &amp;verbose )<br>&nbsp;&nbsp;File("LSPath/TestFile.txt").save( "Test file content" )<br>&nbsp;&nbsp;repo.add( "TestF&#42;.txt" )<br>&nbsp;&nbsp;repo.commit( "[TestFile]", &amp;verbose )<br><br>&nbsp;&nbsp;repo.checkout( "test&#95;branch&#95;1" )<br>&nbsp;&nbsp;repo.pull<br>&nbsp;&nbsp;repo.merge&#95;from( "test&#95;branch&#95;2", &amp;verbose )<br>&nbsp;&nbsp;repo.push( &amp;verbose )<br><br>&nbsp;&nbsp;repo.delete&#95;local&#95;branch( "test&#95;branch&#95;2", &amp;verbose )<br>&nbsp;&nbsp;repo.checkout( "main", &amp;verbose )<br>&nbsp;&nbsp;repo.delete&#95;branch( "test&#95;branch&#95;1", &amp;verbose )<br>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( folder:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Standard/Utility-Library-API#class-GitRepo-compound">GitRepo</a></td><td></td></tr>
<tr>
<td>create( url:<a href="Standard/Core-Library-API#class-String">String</a>, folder:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Standard/Utility-Library-API#class-GitRepo-compound">GitRepo</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>folder</td><td><a href="Standard/FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>url</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>add( pattern:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>branch()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>branches()</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>checkout( branch:<a href="Standard/Core-Library-API#class-String">String</a>, &create_branch, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>clone( [branch=null:<a href="Standard/Core-Library-API#class-String">String</a>], &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>commit( message:<a href="Standard/Core-Library-API#class-String">String</a>, &all, &allow_empty, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>create&#95;branch( branch:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>delete&#95;branch( branch_name:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>delete&#95;local&#95;branch( branch_name:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Deletes the specified branch locally. The specified branch cannot be the current branch. </td></tr>
<tr>
<td>delete&#95;remote&#95;branch( branch_name:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Deletes the specified branch from the origin. </td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;local&#95;changes()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;remote&#95;changes()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Note: the response may take a few moments. Due to the delay it is not recommended to automatically call this method frequentlly. </td></tr>
<tr>
<td>head( &short )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>local&#95;branch&#95;exists( branch_name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>merge&#95;from( from_branch:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Utility-Library-API#class-GitRepo-compound">GitRepo</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>pull( &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>push( &force, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Pushes this branch to the origin, setting up remote tracking if necessary. </td></tr>
<tr>
<td>set&#95;origin( url:<a href="Standard/Core-Library-API#class-String">String</a>, &verbose )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>tag()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;GitRepo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# TextDocFormatter.rogue
<a name="class-TextDocFormatter"><h2>class TextDocFormatter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur_indent</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>cur_line</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>max_width</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>tab_spaces</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>tab_width</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Used for word wrap line length calculations. Leading tabs are preserved but internal tabs are converted to this many spaces. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>format( text:<a href="Standard/Core-Library-API#class-String">String</a>, [max_width=80:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>], &console_width_limited=true )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>indent&#95;length( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>leading&#95;indent( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>output&#95;cur&#95;line()</td><td></td><td></td></tr>
</table>


# Timer.rogue
<a name="class-Timer"><h2>class Timer</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>counting_down</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>start_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>stop_time</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Real?</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( &stopped )</td><td></td><td></td></tr>
<tr>
<td>init( duration:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, &stopped )</td><td></td><td></td></tr>
<tr>
<td>elapsed()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>elapsed&#95;ms()</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>is&#95;expired()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;running()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;stopped()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator+( delta_time:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Utility-Library-API#class-Timer">Timer</a></td><td>
Increase the elapsed interval of this stopwatch. </td></tr>
<tr>
<td>operator-( delta_time:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Utility-Library-API#class-Timer">Timer</a></td><td>
Decrease the elapsed interval of this stopwatch. </td></tr>
<tr>
<td>progress()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Count-down: returns elapsed / duration Count-up:   returns 0 </td></tr>
<tr>
<td>remaining()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
If a count-up timer, returns 0. If count-down, return 0 &lt;= seconds remaining &lt;= duration. </td></tr>
<tr>
<td>restart()</td><td></td><td></td></tr>
<tr>
<td>start()</td><td></td><td>
Starts if currently stopped; otherwise no effect. </td></tr>
<tr>
<td>stop()</td><td></td><td>
Stops if currently running; otherwise no effect. </td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# UUID.rogue
<a name="class-UUID"><h2>class UUID</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>as_string</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# VariantListPool.rogue
<a name="class-VariantListPool-OBsingletonCB"><h2>class VariantListPool [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-ObjectPoolDataType-singleton">ObjectPool&lt;&lt;Variant&gt;&gt;</a>


### Description
USAGE <br>&nbsp;&nbsp;# High GC impact if called frequently<br>&nbsp;&nbsp;obj.call( @[1,2] )<br><br>&nbsp;&nbsp;# Low/No GC impact if called frequently<br>&nbsp;&nbsp;uses Utility/VariantListPool<br>&nbsp;&nbsp;...<br>&nbsp;&nbsp;use args = VariantListPool<br>&nbsp;&nbsp;&nbsp;&nbsp;args.add( 1 )<br>&nbsp;&nbsp;&nbsp;&nbsp;args.add( 2 )<br>&nbsp;&nbsp;&nbsp;&nbsp;obj.call( args )<br>&nbsp;&nbsp;endUse<br>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>available</td><td><a href="Standard/Collection-Library-API#class-Variant">Variant[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
</table>


# VersionNumber.rogue
<a name="class-VersionNumber-OBcompoundCB"><h2>class VersionNumber [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( version:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Utility-Library-API#class-VersionNumber-compound">VersionNumber</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>version</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>is&#95;compatible&#95;with( other:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;compatible&#95;with( other:<a href="Standard/Utility-Library-API#class-VersionNumber-compound">VersionNumber</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if all parts of the shorter version are equal to the corresponding parts of the longer version. <br><br>Examples <br>&nbsp;&nbsp;VersionNumber("3").is&#95;compatible&#95;with("3.2")   -&gt; true<br>&nbsp;&nbsp;VersionNumber("3.1").is&#95;compatible&#95;with("3.2") -&gt; false<br></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Utility-Library-API#class-VersionNumber-compound">VersionNumber</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Compares two multipart versions and returns: <br>&nbsp;&nbsp;-1 if this &lt; other<br>&nbsp;&nbsp;&nbsp;0 if this = other<br>&nbsp;&nbsp;&nbsp;1 if this &gt; other<br><br>Each version can have any number of parts; mismatched numbers of parts are allowed. "Missing" parts are treated as 0. <br><br>No allocations are made to perform the comparison. <br><br>Examples: <br><br>&nbsp;&nbsp;compare&#95;versions("1.0",   "1.0.0") -&gt;  0<br>&nbsp;&nbsp;compare&#95;versions("1.0",   "1.0.1") -&gt; -1<br>&nbsp;&nbsp;compare&#95;versions("1.10.0","1.2.3") -&gt;  1<br></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Utility-Library-API#class-VersionNumber-compound">VersionNumber</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>part( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;VersionNumber&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


