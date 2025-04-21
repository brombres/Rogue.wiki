# BMP.rogue
<a name="class-BMP-OBsingletonCB"><h2>class BMP [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


<a name="class-BMPBitField-OBcompoundCB"><h2>class BMPBitField [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( bitmask:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, left_shift_for_argb:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Codec-Library-API#class-BMPBitField-compound">BMPBitField</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bitmask</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>left_shift_for_argb</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bit&#95;count()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bit&#95;shift()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Codec-Library-API#class-BMPBitField-compound">BMPBitField</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#class-BMPBitField-compound">BMPBitField</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>reader( [next=null:<a href="Standard/Codec-Library-API#class-BMPColorComponentReader">BMPColorComponentReader</a>] )</td><td><a href="Standard/Codec-Library-API#class-BMPColorComponentReader">BMPColorComponentReader</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;BMPBitField&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-BMPColorComponentReader"><h2>class BMPColorComponentReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bits</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Codec-Library-API#class-BMPColorComponentReader">BMPColorComponentReader</a></td><td></td></tr>
<tr>
<td>shift</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( bitfield:<a href="Standard/Codec-Library-API#class-BMPBitField-compound">BMPBitField</a>, [next=null:<a href="Standard/Codec-Library-API#class-BMPColorComponentReader">BMPColorComponentReader</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( bits:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, shift:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [next=null:<a href="Standard/Codec-Library-API#class-BMPColorComponentReader">BMPColorComponentReader</a>] )</td><td></td><td></td></tr>
<tr>
<td>read( reader:<a href="Standard/IO-Library-API#class-BitReader">BitReader</a>, [argb=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


<a name="class-BMPDecoder"><h2>class BMPDecoder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decode( encoded_bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, [bitmap=null:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a>] )</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
</table>


<a name="class-BMPReader"><h2>class BMPReader</h2></a>

extends <a href="Standard/IO-Library-API#class-BitReader">BitReader</a>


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
<td>read&#95;int24&#95;lh()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read&#95;int32&#95;lh()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read&#95;uint16&#95;lh()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


<a name="enum-BMPVersion"><h2>enum BMPVersion</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>BITMAPCOREHEADER</td><td>12</td><td></td></tr>
<tr>
<td>OS22XBITMAPHEADER16</td><td>16</td><td></td></tr>
<tr>
<td>OS22XBITMAPHEADER64</td><td>64</td><td></td></tr>
<tr>
<td>BITMAPINFOHEADER</td><td>40</td><td></td></tr>
<tr>
<td>BITMAPV2INFOHEADER</td><td>52</td><td></td></tr>
<tr>
<td>BITMAPV3INFOHEADER</td><td>56</td><td></td></tr>
<tr>
<td>BITMAPV4HEADER</td><td>108</td><td></td></tr>
<tr>
<td>BITMAPV5HEADER</td><td>124</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-BMPVersion">BMPVersion[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Codec-Library-API#enum-BMPVersion">BMPVersion</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Codec-Library-API#enum-BMPVersion">BMPVersion</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Codec-Library-API#enum-BMPVersion">BMPVersion</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#enum-BMPVersion">BMPVersion</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# CPR.rogue
<a name="class-CPRCompressor"><h2>class CPRCompressor</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>backlinks</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>counts</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>literals</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>max_jumps</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>max_length</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>most_recent</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>next_32_bits</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>offsets</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>compress( data:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>compress( data:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>compress( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>find&#95;longest&#95;prior&#95;sequence( limit:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>(Int32,Int32)</td><td></td></tr>
<tr>
<td>find&#95;next&#95;repeat&#95;sequence( i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>(Int32,Int32,Int32)</td><td></td></tr>
<tr>
<td>on&#95;literal&#95;sequence( i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;repeat&#95;sequence( i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, i0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>post&#95;process( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>post&#95;process&#95;counts( literals:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>post&#95;process&#95;literals( counts:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>post&#95;process&#95;offsets( offsets:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>sequence&#95;length( i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>write&#95;section( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, writer:<a href="Standard/IO-Library-API#class-DataWriter">DataWriter</a> )</td><td></td><td></td></tr>
</table>


<a name="class-CPRDecompressor"><h2>class CPRDecompressor</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decompress( data:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>decompress( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>preprocess( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>preprocess&#95;counts( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>preprocess&#95;literals( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>preprocess&#95;offsets( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read&#95;stored&#95;bytes( reader:<a href="Standard/IO-Library-API#class-DataReader">DataReader</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


# CRC32.rogue
<a name="class-CRC---OBcompoundCB"><h2>class CRC32 [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
USAGE <br>&nbsp;&nbsp;uses Codec/CRC32<br><br>&nbsp;&nbsp;local crc32 = CRC32(bytes)      # faster<br><br>&nbsp;&nbsp;&nbsp;&nbsp;OR<br><br>&nbsp;&nbsp;local crc32 = CRC32()<br>&nbsp;&nbsp;crc32.add( bytes )              # faster<br>&nbsp;&nbsp;&nbsp;&nbsp;OR<br>&nbsp;&nbsp;crc32.add( forEach in bytes )   # slower<br><br>&nbsp;&nbsp;println crc32-&gt;Int32<br>&nbsp;&nbsp;println crc32-&gt;String<br>
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>crc32_table</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [hash=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Codec-Library-API#class-CRC32-compound">CRC32</a></td><td></td></tr>
<tr>
<td>create( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Codec-Library-API#class-CRC32-compound">CRC32</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>hash</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( byte:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>add( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#class-CRC32-compound">CRC32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;CRC32&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Huffman.rogue
<a name="class-HuffmanBuilder"><h2>class HuffmanBuilder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_node_lookup</td><td><a href="Standard/Collection-Library-API#class-HuffmanNode">HuffmanNode[]</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>large_node_lookup</td><td><a href="Standard/Collection-Library-API#class-TableKeyTypeValueType">[Int32:HuffmanNode]</a></td><td></td></tr>
<tr>
<td>literal_bits</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>max_value</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>min_value</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>nodes</td><td><a href="Standard/Collection-Library-API#class-HuffmanNode">HuffmanNode[]</a></td><td></td></tr>
<tr>
<td>root</td><td><a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>add( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>add( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>add( values:<a href="Standard/Collection-Library-API#class-Int32">Int32[]</a> )</td><td></td><td></td></tr>
<tr>
<td>add( values:<a href="Standard/Collection-Library-API#class-Int32">Int32[]</a>, i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>compression()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>construct()</td><td><a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td></td></tr>
<tr>
<td>deconstruct()</td><td></td><td></td></tr>
<tr>
<td>register( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, node:<a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a> )</td><td></td><td>
Only necessary if you want to pass in an extended HuffmanNode to control reading and writing. </td></tr>
<tr>
<td>root()</td><td><a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>write( writer:<a href="Standard/IO-Library-API#class-BitWriter">BitWriter</a> )</td><td></td><td></td></tr>
</table>


<a name="class-HuffmanNode"><h2>class HuffmanNode</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bits</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>left</td><td><a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( left:<a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a>, right:<a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a> )</td><td></td><td></td></tr>
<tr>
<td>init( reader:<a href="Standard/IO-Library-API#class-BitReader">BitReader</a>, value_bits:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, [pattern=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>], [bits=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>assign&#95;bit&#95;patterns( [pattern=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>], [bits=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>bit&#95;size( literal_bits:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>collect&#95;leaves( nodes:<a href="Standard/Collection-Library-API#class-HuffmanNode">HuffmanNode[]</a> )</td><td></td><td></td></tr>
<tr>
<td>read( reader:<a href="Standard/IO-Library-API#class-BitReader">BitReader</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>write( writer:<a href="Standard/IO-Library-API#class-BitWriter">BitWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;definition( writer:<a href="Standard/IO-Library-API#class-BitWriter">BitWriter</a>, literal_bits:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-HuffmanReader"><h2>class HuffmanReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>literal_bits</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reader</td><td><a href="Standard/IO-Library-API#class-BitReader">BitReader</a></td><td></td></tr>
<tr>
<td>remaining</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>root</td><td><a href="Standard/Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, i1:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( reader:<a href="Standard/IO-Library-API#class-BitReader">BitReader</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Codec-Library-API#class-HuffmanReader">HuffmanReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>queue&#95;next()</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>read&#95;definition()</td><td></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Int32">Int32[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, [max=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td>
Read values and store them into the given file </td></tr>
<tr>
<td>read&#95;bytes( [max=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>read&#95;string( [max=0:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-HuffmanWriter"><h2>class HuffmanWriter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>builder</td><td><a href="Standard/Codec-Library-API#class-HuffmanBuilder">HuffmanBuilder</a></td><td></td></tr>
<tr>
<td>granularity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
The proportions of most-frequent and least-frequent bytes can change over the course of a dataset so HuffmanWriter buffers values and checks every 'granularity' number of values for a worsening compression ratio and writes out the buffer using the best chunk size. 'granularity' is automatically adjusted by write(Byte[]) and write(Int32[]) to be 1/256th of the total data size. <br><br>In other words, if granularity is set to 1024 then the compression ratio will be evaluated at buffer sizes 1024, 2048, 3072, etc. If the compression ratio improves for 2048 and 3072 but gets worse for 4096, 3072 values will be written out and a new Huffman Tree will be created with the remaining 1024 bytes. </td></tr>
<tr>
<td>output_bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>prev_compression</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>writer</td><td><a href="Standard/IO-Library-API#class-BitWriter">BitWriter</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( output_bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( writer:<a href="Standard/IO-Library-API#class-BitWriter">BitWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>init( writer:<a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>adjust&#95;granularity( total_count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Optional </td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Codec-Library-API#class-HuffmanWriter">HuffmanWriter</a></td><td></td></tr>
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
<td>write&#95;buffered&#95;chunk()</td><td></td><td></td></tr>
<tr>
<td>write( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>write( values:<a href="Standard/Collection-Library-API#class-Int32">Int32[]</a> )</td><td></td><td></td></tr>
</table>


# JPEG.rogue
<a name="class-JPEGDecoder"><h2>class JPEGDecoder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native39</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>encoded_bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_handler</td><td><a href="Standard/Codec-Library-API#class-JPEGErrorHandler-compound">JPEGErrorHandler</a></td><td></td></tr>
<tr>
<td>image_height</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>image_width</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decode( encoded_bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, [dest_bitmap=null:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a>], &make_power_of_two )</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>image&#95;size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-JPEGEncoder"><h2>class JPEGEncoder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native68</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>error_handler</td><td><a href="Standard/Codec-Library-API#class-JPEGErrorHandler-compound">JPEGErrorHandler</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>encode( bitmap:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a>, [encoded_bytes=null:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>], [quality=75:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


<a name="class-JPEGErrorHandler-OBcompoundCB"><h2>class JPEGErrorHandler [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native43</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native44</td><td>RogueCNativeProperty</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#class-JPEGErrorHandler-compound">JPEGErrorHandler</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;JPEGErrorHandler&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# JSON.rogue
<a name="class-JSON"><h2>class JSON</h2></a>

extends <a href="Standard/Core-Library-API#class-String">String</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>load( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [error_log=null:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>parse( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [error_log=null:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>parse( json:<a href="Standard/Core-Library-API#class-String">String</a>, [error_log=null:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>save( value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>, file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [formatted=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [omit_commas=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>at_newline</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
in whole characters </td></tr>
<tr>
<td>cursor_index</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
in characters </td></tr>
<tr>
<td>cursor_offset</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
in bytes </td></tr>
<tr>
<td>data</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>hashcode</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>indent</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is_ascii</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
makes indexing easier if true </td></tr>
<tr>
<td>is_immutable</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>parse( [error_log=null:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-JSONParseError"><h2>class JSONParseError</h2></a>

extends <a href="Standard/Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Standard/Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( message:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-JSONParser"><h2>class JSONParser</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>reader</td><td><a href="Standard/IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( json:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( reader:<a href="Standard/IO-Library-API#class-Scanner">Scanner</a> )</td><td></td><td></td></tr>
<tr>
<td>consume&#95;spaces()</td><td></td><td></td></tr>
<tr>
<td>consume&#95;whitespace()</td><td></td><td></td></tr>
<tr>
<td>consume&#95;whitespace&#95;and&#95;eols()</td><td></td><td></td></tr>
<tr>
<td>consume( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;identifier()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>parse&#95;hex&#95;quad()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>parse&#95;identifier()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parse&#95;number()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>parse&#95;string()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>parse&#95;value()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>parse&#95;list( [open_ch='[':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>], [close_ch=']':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>parse&#95;table( [open_ch='{':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>], [close_ch='}':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>] )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


# PNG.rogue
<a name="class-PNGDecoder"><h2>class PNGDecoder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native40</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native41</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native42</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>image_height</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>image_width</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reader</td><td><a href="Standard/Collection-Library-API#class-ListReaderDataType">ListReader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decode( encoded_bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, &make_power_of_two )</td><td><a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>image&#95;size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-PNGEncoder"><h2>class PNGEncoder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native69</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native70</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native71</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>encoded_bytes</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>encode( bitmap:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a>, [encoded_bytes=null:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>] )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


# SHA.rogue
<a name="class-SHA-OBsingletonCB"><h2>class SHA [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
EXAMPLE USAGE <br>&nbsp;&nbsp;uses Codec/SHA<br><br>&nbsp;&nbsp;println SHA.sha256( "" )<br>&nbsp;&nbsp;&nbsp;&nbsp;# E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855<br><br>&nbsp;&nbsp;println SHA.sha256( "hello world" )<br>&nbsp;&nbsp;&nbsp;&nbsp;# B94D27B9934D3E08A52E52D7DA7DABFAC484EFE37A5380EE9088F7ACE2EFCDE9<br><br>&nbsp;&nbsp;println SHA.sha256( Byte[][...] )<br>&nbsp;&nbsp;println SHA.sha256( File(...) )<br>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>k</td><td><a href="Standard/Collection-Library-API#class-Int">Int[]</a></td><td>
Round constants (first 32 bits of the fractional parts of the cube roots of the first 64 primes 2..311) </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>sha256( bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>sha256( data_reader:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a>, byte_count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
Note 1: All variables are 32 bit unsigned integers and addition is calculated modulo 232 Note 2: For each round, there is one round constant k[i] and one entry in the message <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;schedule array w[i], 0 ≤ i ≤ 63<br>Note 3: The compression function uses 8 working variables, a through h Note 4: Big-endian convention is used when expressing the constants in this pseudocode, <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;and when parsing message block data from bytes to words, for example,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the first word of the input message "abc" after padding is 0x61626380<br></td></tr>
<tr>
<td>sha256( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>sha256( st:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-SHA---DataReader"><h2>class SHA256DataReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>byte_position</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bytes_remaining</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>data_count</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>next_result</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>padding</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( data:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( data:<a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a>, data_count:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Pre-processing (Padding) begin with the original message of length L bits append a single '1' bit append K '0' bits, where K is the minimum number &gt;= 0 such that L + 1 + K + 64 is a multiple of 512 append L as a 64-bit big-endian integer, making the total post-processed length a multiple of 512 bits such that the bits in the message are [L data bits, 1, K zero bits, L in 64 bits] = k*512 total bits </td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Codec-Library-API#class-SHA256DataReader">SHA256DataReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>prepare&#95;next&#95;result()</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read&#95;byte()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Int32">Int32[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# UTF16String.rogue
<a name="class-UTF--String"><h2>class UTF16String</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/Core-Library-API#class-Poolable-OBaspectCB">Poolable</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>data</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( utf16_bytes:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( wchar_data:<a href="Standard-Library-API#class-RogueWordPointer-compound">RogueWordPointer</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;return&#95;to&#95;pool()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# ValueCompressor.rogue
<a name="class-ValueIDLookupTable"><h2>class ValueIDLookupTable</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>id_list</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( info:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>get( index_string:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ValueIDTableBuilder"><h2>class ValueIDTableBuilder</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>id_list</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>id_table</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>get( value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


# WAV.rogue
<a name="class-WAV"><h2>class WAV</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bit_depth</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>channels</td><td><a href="Standard/Collection-Library-API#class-WAVChannel">WAVChannel[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>format</td><td><a href="Standard/Codec-Library-API#enum-WAVFormat">WAVFormat</a></td><td></td></tr>
<tr>
<td>page_align</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>sample_rate</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( format:<a href="Standard/Codec-Library-API#enum-WAVFormat">WAVFormat</a>, bit_depth:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, sample_rate:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>create&#95;channel()</td><td><a href="Standard/Codec-Library-API#class-WAVChannel">WAVChannel</a></td><td></td></tr>
<tr>
<td>save( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>validate()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-WAVChannel"><h2>class WAVChannel</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>samples</td><td><a href="Standard/Collection-Library-API#class-Real32">Real32[]</a></td><td></td></tr>
<tr>
<td>wav</td><td><a href="Standard/Codec-Library-API#class-WAV">WAV</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( wav:<a href="Standard/Codec-Library-API#class-WAV">WAV</a> )</td><td></td><td></td></tr>
<tr>
<td>add( sample:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>read( reader:<a href="Standard/IO-Library-API#class-DataReader">DataReader</a> )</td><td></td><td></td></tr>
<tr>
<td>write( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, writer:<a href="Standard/IO-Library-API#class-DataWriter">DataWriter</a> )</td><td></td><td></td></tr>
</table>


<a name="class-WAVDecoder-OBsingletonCB"><h2>class WAVDecoder [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
http://www-mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html http://tiny.systems/software/soundProgrammer/WavFormatDocs.pdf 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>reader</td><td><a href="Standard/IO-Library-API#class-DataReader">DataReader</a></td><td></td></tr>
<tr>
<td>wav</td><td><a href="Standard/Codec-Library-API#class-WAV">WAV</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decode( reader:<a href="Standard/IO-Library-API#class-DataReader">DataReader</a>, wav:<a href="Standard/Codec-Library-API#class-WAV">WAV</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>id&#95;to&#95;string( id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read&#95;another&#95;chunk()</td><td></td><td></td></tr>
</table>


<a name="class-WAVEncoder-OBsingletonCB"><h2>class WAVEncoder [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>encode( wav:<a href="Standard/Codec-Library-API#class-WAV">WAV</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>encoded&#95;size( wav:<a href="Standard/Codec-Library-API#class-WAV">WAV</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="enum-WAVFormat"><h2>enum WAVFormat</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>PCM</td><td>1</td><td></td></tr>
<tr>
<td>IEEE_FLOAT</td><td>3</td><td></td></tr>
<tr>
<td>ALAW</td><td>6</td><td>
8-bit ITU-T G.711 A-law </td></tr>
<tr>
<td>MULAW</td><td>7</td><td>
8-bit ITU-T G.711 µ-law </td></tr>
<tr>
<td>EXTENSIBLE</td><td>65534</td><td>
Determined by SubFormat </td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-WAVFormat">WAVFormat[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Codec-Library-API#enum-WAVFormat">WAVFormat</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Codec-Library-API#enum-WAVFormat">WAVFormat</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#enum-WAVFormat">WAVFormat</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# XML.rogue
<a name="class-XML"><h2>class XML</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next_column</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>next_filepath</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next_line</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( content:<a href="Standard/Core-Library-API#class-String">String</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>create( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>create( filepath:<a href="Standard/Core-Library-API#class-String">String</a>, content:<a href="Standard/Core-Library-API#class-String">String</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>element( [name=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>list()</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>set&#95;position( filepath:<a href="Standard/Core-Library-API#class-String">String</a>, line:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, column:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>text( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>attributes</td><td><a href="Standard/Collection-Library-API#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
<tr>
<td>children</td><td><a href="Standard/Collection-Library-API#class-XML">XML[]</a></td><td></td></tr>
<tr>
<td>column</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type</td><td><a href="Standard/Codec-Library-API#enum-XMLNodeType">XMLNodeType</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( type:<a href="Standard/Codec-Library-API#enum-XMLNodeType">XMLNodeType</a>, [text=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td></td><td></td></tr>
<tr>
<td>add( child:<a href="Standard/Codec-Library-API#class-XML">XML</a> )</td><td></td><td></td></tr>
<tr>
<td>content()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
'children' returns a list of XML nodes but 'content' returns them in string form </td></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>find( fn:Function(XML)-&gt;Logical )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>insert( child:<a href="Standard/Codec-Library-API#class-XML">XML</a>, [before_index=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>is&#95;list()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;text()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;element( [name=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;end&#95;tag( [name=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;start&#95;tag( [name=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>set( name:<a href="Standard/Core-Library-API#class-String">String</a>, value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( &formatted )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>write( builder:<a href="Standard/Core-Library-API#class-String">String</a>, &formatted )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="enum-XMLNodeType"><h2>enum XMLNodeType</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
has a name and possibly attributes and child nodes 
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>ELEMENT</td><td>0</td><td>
has a name and possibly attributes and child nodes </td></tr>
<tr>
<td>LIST</td><td>1</td><td>
unnamed element with no attributes, just children </td></tr>
<tr>
<td>TEXT</td><td>2</td><td>
a text node with no attributes or children </td></tr>
<tr>
<td>START_TAG</td><td>3</td><td>
intermediate type </td></tr>
<tr>
<td>END_TAG</td><td>4</td><td>
intermediate type </td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-XMLNodeType">XMLNodeType[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Codec-Library-API#enum-XMLNodeType">XMLNodeType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Codec-Library-API#enum-XMLNodeType">XMLNodeType</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#enum-XMLNodeType">XMLNodeType</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-XMLNodifier"><h2>class XMLNodifier</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>nodes</td><td><a href="Standard/Collection-Library-API#class-XML">XML[]</a></td><td></td></tr>
<tr>
<td>preformatted</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="Standard/Codec-Library-API#class-XMLScanner">XMLScanner</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>consume&#95;whitespace( builder:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>discard&#95;comment()</td><td></td><td></td></tr>
<tr>
<td>nodify&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>nodify( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Collection-Library-API#class-XML">XML[]</a></td><td></td></tr>
<tr>
<td>nodify( filepath:<a href="Standard/Core-Library-API#class-String">String</a>, content:<a href="Standard/Core-Library-API#class-String">String</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Collection-Library-API#class-XML">XML[]</a></td><td></td></tr>
<tr>
<td>tokenize&#95;end&#95;tag()</td><td></td><td></td></tr>
<tr>
<td>tokenize&#95;tag()</td><td></td><td></td></tr>
<tr>
<td>tokenize&#95;text()</td><td></td><td></td></tr>
</table>


<a name="class-XMLParser"><h2>class XMLParser</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>default_standalone_tags</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>standalone_tags</td><td><a href="Standard/Collection-Library-API#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>add&#95;standalone&#95;tag( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td>
name example: image </td></tr>
<tr>
<td>collapse&#95;nodes( nodes:<a href="Standard/Collection-Library-API#class-XML">XML[]</a> )</td><td></td><td></td></tr>
<tr>
<td>configure&#95;standalone&#95;tags()</td><td></td><td></td></tr>
<tr>
<td>parse( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
<tr>
<td>parse( filepath:<a href="Standard/Core-Library-API#class-String">String</a>, content:<a href="Standard/Core-Library-API#class-String">String</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Codec-Library-API#class-XML">XML</a></td><td></td></tr>
</table>


<a name="class-XMLScanner"><h2>class XMLScanner</h2></a>

extends <a href="Standard/IO-Library-API#class-Scanner">Scanner</a>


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
<td>filepath</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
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
<td>init( filepath:<a href="Standard/Core-Library-API#class-String">String</a>, content:<a href="Standard/Core-Library-API#class-String">String</a>, [line=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [column=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>consume&#95;whitespace()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>consume&#95;end&#95;tag( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;end&#95;tag( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>scan&#95;lowercase&#95;id()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Zip.rogue
<a name="class-Zip"><h2>class Zip</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native77</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>compression</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
0 (uncompressed) to 9 (maximum compression) </td></tr>
<tr>
<td>filepath</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>mode</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
CLOSED, READ, WRITE, APPEND, DELETE (can change frequently internally) </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( zipfile:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [compression=Zip.COMPRESSION_DEFAULT:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>add( archive_filepath:<a href="Standard/Core-Library-API#class-String">String</a>, data:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, [compression=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>], &verbose )</td><td></td><td></td></tr>
<tr>
<td>add( archive_filepath:<a href="Standard/Core-Library-API#class-String">String</a>, data:<a href="Standard/Core-Library-API#class-String">String</a>, [compression=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>], &verbose )</td><td></td><td></td></tr>
<tr>
<td>add( archive_filepath:<a href="Standard/Core-Library-API#class-String">String</a>, file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [compression=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>], &verbose )</td><td></td><td></td></tr>
<tr>
<td>add( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [compression=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>], &ignore_hidden=true, &verbose )</td><td></td><td></td></tr>
<tr>
<td>add( files:<a href="Standard/FileIO-Library-API#class-Files">Files</a>, [compression=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int32?</a>], &ignore_hidden=true, &verbose )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>extract( folder:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, &verbose )</td><td></td><td></td></tr>
<tr>
<td>find( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Collection-Library-API#class-ZipEntry">ZipEntry[]</a></td><td></td></tr>
<tr>
<td>find( pattern:<a href="Standard/FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="Standard/Collection-Library-API#class-ZipEntry">ZipEntry[]</a></td><td>
Examples: <br>&nbsp;&nbsp;zip.find( "ExactName.txt" ) -&gt; result count 0 or 1<br>&nbsp;&nbsp;zip.find( "&#42;.txt" ) -&gt; result count 0+<br></td></tr>
<tr>
<td>get( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Codec-Library-API#class-ZipEntry-compound">ZipEntry</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>open( zipfile:<a href="Standard/FileIO-Library-API#class-File-compound">File</a>, [compression=Zip.COMPRESSION_DEFAULT:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>], [new_mode=Zip.CLOSED:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>remove( list:<a href="Standard/Collection-Library-API#class-ZipEntry">ZipEntry[]</a> )</td><td></td><td></td></tr>
<tr>
<td>remove( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>remove( pattern:<a href="Standard/FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;compression( new_compression:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;mode( new_mode:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ZipEntry-OBcompoundCB"><h2>class ZipEntry [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( zip:<a href="Standard/Codec-Library-API#class-Zip">Zip</a>, name:<a href="Standard/Core-Library-API#class-String">String</a>, is_folder:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>, size:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, crc32:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Codec-Library-API#class-ZipEntry-compound">ZipEntry</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>crc32</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_folder</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>zip</td><td><a href="Standard/Codec-Library-API#class-Zip">Zip</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>extract&#95;bytes()</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>extract&#95;string()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>extract( buffer:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>extract( file:<a href="Standard/FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Codec-Library-API#class-ZipEntry-compound">ZipEntry</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ZipEntry&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


