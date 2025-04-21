# BitIO.rogue
<a name="class-BitReader"><h2>class BitReader</h2></a>

extends <a href="Standard/IO-Library-API#class-DataReader">DataReader</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bit_buffer</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>buffer_count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>input</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another( nbits:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>peek( nbits:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( nbits:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


<a name="class-BitWriter"><h2>class BitWriter</h2></a>

extends <a href="Standard/IO-Library-API#class-DataWriter">DataWriter</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bit_buffer</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>buffer_count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>output</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td>
Only non-null when used with certain constructors </td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, nbits:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


# DataIO.rogue
<a name="class-DataReader"><h2>class DataReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>input</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( input:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>init( list:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-DataReader">DataReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read&#95;byte()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read&#95;bytes()</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read&#95;int16()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Reads 2 bytes in high-low order, e.g. [99,AA] -&gt; 99AA </td></tr>
<tr>
<td>read&#95;int16&#95;low&#95;high()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Reads 2 bytes in low-high order, e.g. [99,AA] -&gt; AA99 </td></tr>
<tr>
<td>read&#95;int32()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Reads 4 bytes in high-low order, e.g. [88,99,AA,BB] -&gt; 8899AABB </td></tr>
<tr>
<td>read&#95;int32&#95;low&#95;high()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Reads 4 bytes in low-high order, e.g. [88,99,AA,BB] -&gt; BBAA9988 </td></tr>
<tr>
<td>read&#95;int32&#95;native&#95;byte&#95;order()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read&#95;int32x()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read&#95;int64()</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>read&#95;int64x()</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Reads a variable-length encoded value that is stored in 1..10 bytes (or more if alignment padding is used). Encoded values are treated as signed. <br><br>- If the first two bits are not "10" then the first byte is cast to <br>&nbsp;&nbsp;a signed integer value and returned. This allows for the range<br>&nbsp;&nbsp;-64..127 using the following bit patterns:<br><br>&nbsp;&nbsp;&nbsp;&nbsp;0xxxxxxx    0 .. 127<br>&nbsp;&nbsp;&nbsp;&nbsp;11xxxxxx  -64 ..  -1<br><br>- If the first two bits are "10" then the data has been encoded <br>&nbsp;&nbsp;in the next 6 bits as well as any number of following bytes,<br>&nbsp;&nbsp;using 7 data bits per byte with an MSBit of 0 representing a halt<br>&nbsp;&nbsp;or 1 a continuation. The next bit after the leading 10 is<br>&nbsp;&nbsp;treated as negative magnitude.<br><br>&nbsp;&nbsp;&nbsp;&nbsp;10xxxxxx 0yyyyyyy            (13-bit number xxxxxxyyyyyyy)<br>&nbsp;&nbsp;&nbsp;&nbsp;10xxxxxx 1yyyyyyy 0zzzzzzz   (20-bit number xxxxxxyyyyyyyzzzzzzz)<br>&nbsp;&nbsp;&nbsp;&nbsp;etc.<br></td></tr>
<tr>
<td>read&#95;logical()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read&#95;real()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>read&#95;real32()</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>read&#95;real64()</td><td><a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read&#95;bytes( buffer:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read&#95;colors( [buffer=Graphics::Color[]:<a href="Standard/Collection-Library-API#class-ListDataType">Color[]</a>], [aligned_data=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td><a href="Standard/Collection-Library-API#class-ListDataType">Color[]</a></td><td></td></tr>
<tr>
<td>read&#95;string( [buffer=String():<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-DataWriter"><h2>class DataWriter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>, <a href="Standard/Core-Library-API#class-Poolable-OBaspectCB">Poolable</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>int64x&#95;byte&#95;count( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
See read_int64x for format notes. </td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>output</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td>
Only non-null when used with certain constructors </td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( output:<a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>init( output_bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;return&#95;to&#95;pool()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-DataWriter">DataWriter</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Standard/Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Standard/Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>output&#95;bytes()</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>patch&#95;int32( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;byte( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;bytes( data:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, [index=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [count=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td></td><td></td></tr>
<tr>
<td>write&#95;colors( colors:<a href="Standard/Collection-Library-API#class-ListDataType">Color[]</a>, [align_data=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td></td><td></td></tr>
<tr>
<td>write&#95;int16( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Write 2 bytes in high-low order, e.g. 0x1234 -&gt; [12,34] </td></tr>
<tr>
<td>write&#95;int16&#95;low&#95;high( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Writes 2 bytes in low-high order, e.g. 0x1234 -&gt; [34,12] </td></tr>
<tr>
<td>write&#95;int32( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Writes 4 bytes in high-low order, e.g. 0x12345678 -&gt; [12,34,56,78] </td></tr>
<tr>
<td>write&#95;int32&#95;low&#95;high( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Writes 4 bytes in low-high order, e.g. 0x12345678 -&gt; [78,56,34,12] </td></tr>
<tr>
<td>write&#95;int32&#95;native&#95;byte&#95;order( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;int32x( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;int32x( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, align:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Pass e.g. align=4 to have the output position aligned on a 4-byte boundary AFTER this Int32X is written. </td></tr>
<tr>
<td>write&#95;int64( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;int64x( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td>
See read_int64x for format notes. </td></tr>
<tr>
<td>write&#95;int64x( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, align:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Pass e.g. align=4 to have the output position aligned on a 4-byte boundary AFTER this Int64X is written. </td></tr>
<tr>
<td>write&#95;logical( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;real( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;real32( value:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;real64( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;string( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# ExtendedASCIIReader.rogue
<a name="class-ExtendedASCIIReader"><h2>class ExtendedASCIIReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_reader</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Character?</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( byte_reader:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-ExtendedASCIIReader">ExtendedASCIIReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Character">Character[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# LineReader.rogue
<a name="class-LineReader"><h2>class LineReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>prev</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>source</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Character&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [encoding=StringEncoding.AUTODETECT:<a href="Standard/Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( reader:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a>, [encoding=StringEncoding.AUTODETECT:<a href="Standard/Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( source:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Character&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>init( string:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-LineReader">LineReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>prepare&#95;next()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-String">String[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


# PrintWriter.rogue
<a name="class-BufferedPrintWriter"><h2>class BufferedPrintWriter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="Standard/IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>output</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( output:<a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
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


<a name="class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB"><h2>class BufferedPrintWriter<<$buffer>> [aspect]</h2></a>

incorporates <a href="Standard/IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>$buffer</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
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


<a name="class-PrintWriter-OBaspectCB"><h2>class PrintWriter [aspect]</h2></a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( writer:<a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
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


# Reader.rogue
<a name="class-ReaderOAOA$DataTypeCACA-OBaspectCB"><h2>class Reader<<$DataType>> [aspect]</h2></a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$DataType</td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Scanner.rogue
<a name="class-Scanner"><h2>class Scanner</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>column</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="Standard/Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>source</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>spaces_per_tab</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [spaces_per_tab=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( source:<a href="Standard/Collection-Library-API#class-Character">Character[]</a>, [spaces_per_tab=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], &preserve_crlf )</td><td></td><td></td></tr>
<tr>
<td>init( source:<a href="Standard/Core-Library-API#class-String">String</a>, [spaces_per_tab=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], &preserve_crlf )</td><td></td><td></td></tr>
<tr>
<td>init( value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>, [spaces_per_tab=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], &preserve_crlf )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>consume&#95;eols()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume&#95;spaces()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume&#95;whitespace()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume( pattern:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>, [buffer=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume&#95;any( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume&#95;any( characters:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume&#95;id( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
deprecated </td></tr>
<tr>
<td>consume&#95;identifier( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>location()</td><td><a href="Standard/IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;hex&#95;digit()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;real&#95;number()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;string()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is( pattern:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;identifier( [additional_characters="":<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;number( [base=10:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td>
Zero-based </td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read&#95;hex&#95;value()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Character">Character[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read&#95;line( [buffer=String():<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>scan&#95;real()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>scan&#95;string()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan&#95;args( [separator="":<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>scan&#95;escaped&#95;string( [separator="":<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan&#95;hex&#95;sequence( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>scan&#95;hex&#95;value( [digits=6:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], &variable_length )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>scan&#95;identifier( [additional_characters="":<a href="Standard/Core-Library-API#class-String">String</a>], [buffer=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan&#95;int( [base=10:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>scan&#95;int64( [base=10:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>scan&#95;number&#95;string( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if number string contains a decimal point or an exponent </td></tr>
<tr>
<td>scan&#95;string( open:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>, close:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>, [buffer=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan&#95;string&#95;character( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek&#95;location( new_line:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, new_column:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;location( line:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, column:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;location( loc:<a href="Standard/IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScannerLocation-OBcompoundCB"><h2>class ScannerLocation [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( position:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, line:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, column:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>column</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ScannerLocation&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# ScanPattern.rogue
<a name="class-AnyCharacterScanPattern"><h2>class AnyCharacterScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-LiteralStringScanPattern"><h2>class LiteralStringScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( characters:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-LowHighSetScanPattern"><h2>class LowHighSetScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>invert</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td>
e.g.: _A-Za-z0-9 -&gt; __AZaz09 </td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-OneOrMoreScanPattern"><h2>class OneOrMoreScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScanPattern"><h2>class ScanPattern</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
<tr>
<td>escape( pattern:<a href="Standard/Core-Library-API#class-String">String</a>, at_escape:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>is&#95;next( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ScanPatternList"><h2>class ScanPatternList</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>patterns</td><td><a href="Standard/Collection-Library-API#class-ScanPattern">ScanPattern[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( patterns:<a href="Standard/Collection-Library-API#class-ScanPattern">ScanPattern[]</a> )</td><td></td><td></td></tr>
<tr>
<td>add( pattern:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScanPatternParser-OBsingletonCB"><h2>class ScanPatternParser [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>builder</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>list_start</td><td><a href="Standard/Collection-Library-API#class-Int">Int[]</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="Standard/IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>stack</td><td><a href="Standard/Collection-Library-API#class-ScanPattern">ScanPattern[]</a></td><td></td></tr>
<tr>
<td>state</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>charset&#95;to&#95;scan&#95;pattern( charset:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
<tr>
<td>parse( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


<a name="class-ScanPatternRoot"><h2>class ScanPatternRoot</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>pattern</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Ensure that a zero-length match doesn't return 'true' </td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-SinglesSetScanPattern"><h2>class SinglesSetScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>invert</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ZeroOrMoreScanPattern"><h2>class ZeroOrMoreScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ZeroOrOneScanPattern"><h2>class ZeroOrOneScanPattern</h2></a>

extends <a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="Standard/IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a>, [builder=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# UTF8.rogue
<a name="class-CharacterToUTF-ByteWriter"><h2>class CharacterToUTF8ByteWriter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_writer</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( byte_writer:<a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-CharacterToUTF8ByteWriter">CharacterToUTF8ByteWriter</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Standard/Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Standard/Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Standard/Collection-Library-API#class-Character">Character[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UTF-ByteToCharacterWriter"><h2>class UTF8ByteToCharacterWriter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>character_writer</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Character&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( character_writer:<a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Character&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-UTF8ByteToCharacterWriter">UTF8ByteToCharacterWriter</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Standard/Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Standard/Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UTF-Reader"><h2>class UTF8Reader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_reader</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Character?</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( byte_reader:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-UTF8Reader">UTF8Reader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Character">Character[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Writer.rogue
<a name="class-WriterOAOA$DataTypeCACA-OBaspectCB"><h2>class Writer<<$DataType>> [aspect]</h2></a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Standard/Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Standard/Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Standard/Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


