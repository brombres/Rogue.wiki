<a name="IO"><h1>IO</h1></a>

## BitIO.rogue
<a name="class-BitReader"><h3>class BitReader</h3></a>

extends <a href="IO-Library-API#class-DataReader">DataReader</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bit_buffer</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>buffer_count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>input</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>has_another( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-BitWriter"><h3>class BitWriter</h3></a>

extends <a href="IO-Library-API#class-DataWriter">DataWriter</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bit_buffer</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>buffer_count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>output</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td>
Only non-null when used with certain constructors</td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## DataIO.rogue
<a name="class-DataReader"><h3>class DataReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>input</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( input:<a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-DataReader">DataReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read_byte()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read_bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read_int16()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Reads 2 bytes in high-low order, e.g. [99,AA] -&gt; 99AA</td></tr>
<tr>
<td>read_int16_low_high()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Reads 2 bytes in low-high order, e.g. [99,AA] -&gt; AA99</td></tr>
<tr>
<td>read_int32()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Reads 4 bytes in high-low order, e.g. [88,99,AA,BB] -&gt; 8899AABB</td></tr>
<tr>
<td>read_int32_low_high()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Reads 4 bytes in low-high order, e.g. [88,99,AA,BB] -&gt; BBAA9988</td></tr>
<tr>
<td>read_int32x()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read_int64()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>read_int64x()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Reads a variable-length encoded value that is stored in 1..10 bytes.Encoded values are treated as signed.<br><br>- If the first two bits are not "10" then the first byte is cast to<br>&nbsp;&nbsp;a signed integer value and returned. This allows for the range<br>&nbsp;&nbsp;-64..127 using the following bit patterns:<br><br>&nbsp;&nbsp;&nbsp;&nbsp;0xxxxxxx    0 .. 127<br>&nbsp;&nbsp;&nbsp;&nbsp;11xxxxxx  -64 ..  -1<br><br>- If the first two bits are "10" then the data has been encoded<br>&nbsp;&nbsp;in the next 6 bits as well as any number of following bytes,<br>&nbsp;&nbsp;using 7 data bits per byte with an MSBit of 0 representing a halt<br>&nbsp;&nbsp;or 1 a continuation. The next bit after the leading 10 is<br>&nbsp;&nbsp;treated as negative magnitude.<br><br>&nbsp;&nbsp;&nbsp;&nbsp;10xxxxxx 0yyyyyyy            (13-bit number xxxxxxyyyyyyy)<br>&nbsp;&nbsp;&nbsp;&nbsp;10xxxxxx 1yyyyyyy 0zzzzzzz   (20-bit number xxxxxxyyyyyyyzzzzzzz)<br>&nbsp;&nbsp;&nbsp;&nbsp;etc.<br></td></tr>
<tr>
<td>read_logical()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read_real()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>read_real32()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>read_real64()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Byte[]>>()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read_bytes( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read_string( [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-DataWriter"><h3>class DataWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>int64x_byte_count( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
See read_int64x for format notes.</td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>output</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td>
Only non-null when used with certain constructors</td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( output:<a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>init( output_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-DataWriter">DataWriter</a></td><td></td></tr>
<tr>
<td>output_bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek_end()</td><td></td><td></td></tr>
<tr>
<td>on_end_use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write_byte( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write_bytes( data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, [index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td></td><td></td></tr>
<tr>
<td>write_int16( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Write 2 bytes in high-low order, e.g. 0x1234 -&gt; [12,34]</td></tr>
<tr>
<td>write_int16_low_high( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Writes 2 bytes in low-high order, e.g. 0x1234 -&gt; [34,12]</td></tr>
<tr>
<td>write_int32( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Writes 4 bytes in high-low order, e.g. 0x12345678 -&gt; [12,34,56,78]</td></tr>
<tr>
<td>write_int32_low_high( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Writes 4 bytes in low-high order, e.g. 0x12345678 -&gt; [78,56,34,12]</td></tr>
<tr>
<td>write_int32x( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write_int64( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>write_int64x( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td>
See read_int64x for format notes.</td></tr>
<tr>
<td>write_logical( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>write_real( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>write_real32( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>write_real64( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>write_string( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## ExtendedASCIIReader.rogue
<a name="class-ExtendedASCIIReader"><h3>class ExtendedASCIIReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="#class-OptionalDataType-compound">Character?</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( byte_reader:<a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-ExtendedASCIIReader">ExtendedASCIIReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Character[]>>()</td><td><a href="#class-ListDataType">Character[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="#class-ListDataType">Character[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## LineReader.rogue
<a name="class-LineReader"><h3>class LineReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>prev</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>source</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Character&gt;&gt;</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a>, [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( reader:<a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a>, [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( source:<a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Character&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>init( string:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-LineReader">LineReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>prepare_next()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String[]>>()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-String">String[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## PrintWriter.rogue
<a name="class-BufferedPrintWriter"><h3>class BufferedPrintWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">class BufferedPrintWriter<<$buffer>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>output</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( output:<a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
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
</table>


<a name="class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB"><h3>class BufferedPrintWriter<<$buffer>> [aspect]</h3></a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>$buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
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
</table>


<a name="class-PrintWriter-OBaspectCB"><h3>class PrintWriter [aspect]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( writer:<a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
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
</table>


## Reader.rogue
<a name="class-ReaderOAOA$DataTypeCACA-OBaspectCB"><h3>class Reader<<$DataType>> [aspect]</h3></a>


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
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$DataType</td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## Scanner.rogue
<a name="class-Scanner"><h3>class Scanner</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>column</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="#class-ListDataType">Character[]</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>source</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>spaces_per_tab</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a>, [spaces_per_tab=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( source:<a href="#class-ListDataType">Character[]</a>, [spaces_per_tab=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &preserve_crlf )</td><td></td><td></td></tr>
<tr>
<td>init( source:<a href="Core-Library-API#class-String">String</a>, [spaces_per_tab=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &preserve_crlf )</td><td></td><td></td></tr>
<tr>
<td>init( value:<a href="Core-Library-API#class-Value-compound">Value</a>, [spaces_per_tab=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &preserve_crlf )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>consume_eols()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume_spaces()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume_whitespace()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>location()</td><td><a href="IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a></td><td></td></tr>
<tr>
<td>next_is_hex_digit()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is_real_number()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is_string()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read_hex_value()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>scan_real()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>scan_string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Character[]>>()</td><td><a href="#class-ListDataType">Character[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>consume( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume( pattern:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a>, buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume_any( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume_any( characters:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume_id( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
deprecated</td></tr>
<tr>
<td>consume_identifier( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_another( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is( pattern:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is_identifier( [additional_characters="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is_number( [base=10:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td>
Zero-based</td></tr>
<tr>
<td>read( buffer:<a href="#class-ListDataType">Character[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read_line( [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan_args( [separator="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>scan_escaped_string( [separator="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan_hex_sequence( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>scan_hex_value( [digits=6:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &variable_length )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>scan_identifier( [additional_characters="":<a href="Core-Library-API#class-String">String</a>], buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan_int64( [base=10:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>scan_number_string( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if number string contains a decimal point or an exponent</td></tr>
<tr>
<td>scan_string( open:<a href="Core-Library-API#class-Character-primitive">Character</a>, close:<a href="Core-Library-API#class-Character-primitive">Character</a>, buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan_string_character( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>seek_location( new_line:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_column:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_location( line:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, column:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_location( loc:<a href="IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ScannerLocation-OBcompoundCB"><h3>class ScannerLocation [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( position:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, line:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, column:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>column</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ScannerLocation&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="IO-Library-API#class-ScannerLocation-compound">ScannerLocation</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## ScanPattern.rogue
<a name="class-AnyCharacterScanPattern"><h3>class AnyCharacterScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-LiteralStringScanPattern"><h3>class LiteralStringScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( characters:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-LowHighSetScanPattern"><h3>class LowHighSetScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>invert</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td>
e.g.: _A-Za-z0-9 -&gt; __AZaz09</td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-OneOrMoreScanPattern"><h3>class OneOrMoreScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ScanPattern"><h3>class ScanPattern</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


A regex-like class.<br><br>A Scanner can:- consume(pattern:ScanPattern,[optional-buffer:String])-&gt;Logical- next_is(pattern:ScanPattern)-&gt;Logical<br><br>Special characters:<br>&nbsp;&nbsp;{...} - Defines a subgroup which can contain any pattern elements<br>&nbsp;&nbsp;[...] - Defines a set of characters, only one of which needs match<br>&nbsp;&nbsp;.     - Wild card, matches any character<br>&nbsp;&nbsp;*     - zero or more of the preceding<br>&nbsp;&nbsp;+     - one or more of the preceding<br>&nbsp;&nbsp;?     - preceding is optional (zero or one occurrence)<br><br>Example scan patterns:- Match a typical identifier or variable name:<br>&nbsp;&nbsp;ScanPattern( "[_a-zA-Z][_a-zA-Z0-9]*" )<br><br>- Match a simple integer or real number:<br>&nbsp;&nbsp;ScanPattern( "[0-9]+{\\.[0-9]*}?" )<br><br>local pattern = ScanPattern( scan-pattern )<br>&nbsp;&nbsp;# scan-pattern  = sequence [allowed-count] | set [allowed-count] | "{" scan-pattern "}"<br>&nbsp;&nbsp;# sequence      = [literal-character | "\" literal_character | "."] [allowed-count]<br>&nbsp;&nbsp;# allowed-count = ["*" | "+" | "?"]<br>&nbsp;&nbsp;# set           = "[" [single-character | L-H]+ "]"<br>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
<tr>
<td>escape( pattern:<a href="Core-Library-API#class-String">String</a>, at_escape:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>is_next( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ScanPatternList"><h3>class ScanPatternList</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>patterns</td><td><a href="#class-ListDataType">ScanPattern[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( patterns:<a href="#class-ListDataType">ScanPattern[]</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>add( pattern:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ScanPatternParser-OBsingletonCB"><h3>class ScanPatternParser [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>list_start</td><td><a href="#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>stack</td><td><a href="#class-ListDataType">ScanPattern[]</a></td><td></td></tr>
<tr>
<td>state</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>charset_to_scan_pattern( charset:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
<tr>
<td>parse( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
<tr>
<td>_flush()</td><td></td><td></td></tr>
</table>


<a name="class-ScanPatternRoot"><h3>class ScanPatternRoot</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>pattern</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Ensure that a zero-length match doesn't return 'true'</td></tr>
</table>


<a name="class-SinglesSetScanPattern"><h3>class SinglesSetScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>invert</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ZeroOrMoreScanPattern"><h3>class ZeroOrMoreScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ZeroOrOneScanPattern"><h3>class ZeroOrOneScanPattern</h3></a>

extends <a href="IO-Library-API#class-ScanPattern">ScanPattern</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>operand</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( operand:<a href="IO-Library-API#class-ScanPattern">ScanPattern</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>scan( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## UTF8.rogue
<a name="class-CharacterToUTF-ByteWriter"><h3>class CharacterToUTF8ByteWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_writer</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( byte_writer:<a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-CharacterToUTF8ByteWriter">CharacterToUTF8ByteWriter</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek_end()</td><td></td><td></td></tr>
<tr>
<td>on_end_use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="#class-ListDataType">Character[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UTF-ByteToCharacterWriter"><h3>class UTF8ByteToCharacterWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>character_writer</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Character&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( character_writer:<a href="#class-WriterDataType-aspect">Writer&lt;&lt;Character&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-UTF8ByteToCharacterWriter">UTF8ByteToCharacterWriter</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek_end()</td><td></td><td></td></tr>
<tr>
<td>on_end_use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UTF-Reader"><h3>class UTF8Reader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="#class-OptionalDataType-compound">Character?</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( byte_reader:<a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-UTF8Reader">UTF8Reader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Character[]>>()</td><td><a href="#class-ListDataType">Character[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="#class-ListDataType">Character[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## Writer.rogue
<a name="class-WriterOAOA$DataTypeCACA-OBaspectCB"><h3>class Writer<<$DataType>> [aspect]</h3></a>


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
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek_end()</td><td></td><td></td></tr>
<tr>
<td>on_end_use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


