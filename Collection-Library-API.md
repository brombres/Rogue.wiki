# IndexedSet.rogue
<a name="class-IndexedSetOAOA$DataTypeCACA"><h2>class IndexedSet<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Collection-Library-API#class-IteratorPreferred-OBaspectCB">IteratorPreferred</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>data</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[$DataType:Int]</a></td><td></td></tr>
<tr>
<td>lookup</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>add( value:$DataType )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>difference( other:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$DataType</td><td></td></tr>
<tr>
<td>get( key:$DataType, &locate )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>intersection( other:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$DataType,Int&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator&amp;( other:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator|( other:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>remove( key:$DataType )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>set( key:$DataType, value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>union( other:<a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
</table>


# IteratorPreferred.rogue
<a name="class-IteratorPreferred-OBaspectCB"><h2>class IteratorPreferred [aspect]</h2></a>


### Description
Signals the compiler that when an object with this aspect is being iterated over in a forEach, .iterator() or .reader() should be used instead of .count/.get(). 
# List.rogue
<a name="class-OBRogue--Character-Rogue--IntCBOBCB"><h2>class [Rogue::Character:Rogue::Int][]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native127</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[Character:Int]</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ANSIColorOBCB"><h2>class ANSIColor[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native100</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ANSIColorModeOBCB"><h2>class ANSIColorMode[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native69</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-BigIntOBCB"><h2>class BigInt[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native32</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Math-Library-API#class-BigInt">BigInt</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-BMPBitFieldOBCB"><h2>class BMPBitField[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native62</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#class-BMPBitField-compound">BMPBitField</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-BMPVersionOBCB"><h2>class BMPVersion[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native71</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#enum-BMPVersion">BMPVersion</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ByteOBCB"><h2>class Byte[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native1</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( encoded:<a href="Core-Library-API#class-String">String</a>, &base64, &hex )</td><td></td><td></td></tr>
<tr>
<td>add( encoded:<a href="Core-Library-API#class-String">String</a>, &base64, &hex )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>has&#95;byte&#95;order&#95;mark()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;valid&#95;utf8()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( &base64, &hex, &uppercase, &lowercase )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a these bytes encoded as a string. If &amp;hex is specified, returns a string of hexadecimal digit pairs encoding each byte. Uppercase by default unless &amp;lowercase is specified. <br><br>If &amp;base64 is specified, returns a base64-encoded string. <br><br>Example: <br><br>&nbsp;&nbsp;println Byte[][0,127,160,255]-&gt;String(&amp;hex) # "007FA0FF"<br></td></tr>
<tr>
<td>to&#95;base64( &omit_padding )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-CharacterOBCB"><h2>class Character[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native3</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ConsoleEventOBCB"><h2>class ConsoleEvent[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native53</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ConsoleEventTypeOBCB"><h2>class ConsoleEventType[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native35</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-FileOBCB"><h2>class File[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native91</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-FileDiffHunkOBCB"><h2>class FileDiffHunk[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native118</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Utility-Library-API#class-FileDiffHunk">FileDiffHunk</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-FileDiffLineOBCB"><h2>class FileDiffLine[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native117</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Utility-Library-API#class-FileDiffLine">FileDiffLine</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-FileListingOptionOBCB"><h2>class FileListingOption[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native30</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-GitIgnoreLineOBCB"><h2>class GitIgnoreLine[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native119</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Utility-Library-API#class-GitIgnoreLine">GitIgnoreLine</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-GitIgnoreSectionOBCB"><h2>class GitIgnoreSection[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native121</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Utility-Library-API#class-GitIgnoreSection">GitIgnoreSection</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-GlobalIDOBCB"><h2>class GlobalID[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native16</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-HuffmanNodeOBCB"><h2>class HuffmanNode[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native79</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#class-HuffmanNode">HuffmanNode</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-Int--OBCB"><h2>class Int32[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native33</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-IntOBCB"><h2>class Int[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native22</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ListOAOA$DataTypeCACA"><h2>class List<<$DataType>></h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native37</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td>$DataType</td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ListIteratorOAOA$DataTypeCACA-OBcompoundCB"><h2>class ListIterator<<$DataType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [position=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], [limit=-1:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td>$DataType</td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ListIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;( [result=null:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>] )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&#95;list( [result=null:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>] )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-ListReaderOAOA$DataTypeCACA"><h2>class ListReader<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_limited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>limit</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [position=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, position:<a href="Core-Library-API#class-Int-primitive">Int</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListReaderDataType">ListReader&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$DataType</td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ListType-OBaspectCB"><h2>class ListType [aspect]</h2></a>


<a name="class-ListWorkingCopyOAOA$ElementTypeCACA-OBcompoundCB"><h2>class ListWorkingCopy<<$ElementType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-ListWorkingCopyElementType-compound">ListWorkingCopy&lt;&lt;$ElementType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( list:$ElementType[] )</td><td><a href="Collection-Library-API#class-ListWorkingCopyElementType-compound">ListWorkingCopy&lt;&lt;$ElementType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td>$ElementType[]</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td>$ElementType[]</td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( working_copy:$ElementType[] )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-ListWorkingCopyElementType-compound">ListWorkingCopy&lt;&lt;$ElementType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ListWorkingCopy&lt;&lt;$ElementType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-ListWriterOAOA$DataTypeCACA"><h2>class ListWriter<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListWriterDataType">ListWriter&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


<a name="class-LogicalOBCB"><h2>class Logical[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native108</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-MethodInfoOBCB"><h2>class MethodInfo[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native10</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ObjectOBCB"><h2>class Object[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native99</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Object">Object</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ParameterInfoOBCB"><h2>class ParameterInfo[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native11</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Introspection-Library-API#class-ParameterInfo-compound">ParameterInfo</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-PromiseHandlerOBCB"><h2>class PromiseHandler[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native112</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-PromiseStateOBCB"><h2>class PromiseState[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native111</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-PropertyInfoOBCB"><h2>class PropertyInfo[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native9</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Introspection-Library-API#class-PropertyInfo-compound">PropertyInfo</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-Real--OBCB"><h2>class Real32[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native85</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-RealOBCB"><h2>class Real[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native59</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ScanPatternOBCB"><h2>class ScanPattern[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native21</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="IO-Library-API#class-ScanPattern">ScanPattern</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-SignalConnectionOBCB"><h2>class SignalConnection[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native39</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-SignalConnectionOBCBOBCB"><h2>class SignalConnection[][]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native41</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-SignalConnection">SignalConnection[]</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-SignalIDOBCB"><h2>class SignalID[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native15</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-SpanOBCB"><h2>class Span[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native51</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Span-compound">Span</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-StackTraceFrameOBCB"><h2>class StackTraceFrame[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native19</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-StackTraceFrame-compound">StackTraceFrame</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-StringOBCB"><h2>class String[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native4</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>conjoin( [conjunction="and":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
["alpha","beta","gamma"].conjoin -&gt; "alpha, beta, and gamma" </td></tr>
<tr>
<td>join( [separator="\n":<a href="Core-Library-API#class-String">String</a>], [output=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
A better version of join() for String lists </td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-StringEncodingOBCB"><h2>class StringEncoding[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native27</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#enum-StringEncoding">StringEncoding</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-StyledCharacterOBCB"><h2>class StyledCharacter[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native61</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOA$DataType-$DataTypeCACAOBCB"><h2>class TableEntry<<$DataType,$DataType>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native97</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOA$DataType-Rogue--IntCACAOBCB"><h2>class TableEntry<<$DataType,Rogue::Int>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native46</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,Int&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOA$KeyType-$ValueTypeCACAOBCB"><h2>class TableEntry<<$KeyType,$ValueType>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native43</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOA$KeyType-$ValueTypeOBCBCACAOBCB"><h2>class TableEntry<<$KeyType,$ValueType[]>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native94</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--Character-OBRogue--Character-Rogue--IntCBCACAOBCB"><h2>class TableEntry<<Rogue::Character,[Rogue::Character:Rogue::Int]>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native126</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Character,[Character:Int]&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--Character-Rogue--IntCACAOBCB"><h2>class TableEntry<<Rogue::Character,Rogue::Int>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native125</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Character,Int&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--GlobalID-$DataTypeCACAOBCB"><h2>class TableEntry<<Rogue::GlobalID,$DataType>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native38</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;GlobalID,$DataType&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--GlobalID-Rogue--SignalIDCACAOBCB"><h2>class TableEntry<<Rogue::GlobalID,Rogue::SignalID>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native14</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;GlobalID,SignalID&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--Int---Rogue--HuffmanNodeCACAOBCB"><h2>class TableEntry<<Rogue::Int32,Rogue::HuffmanNode>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native80</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Int32,HuffmanNode&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--SignalID-Rogue--SignalConnectionOBCBCACAOBCB"><h2>class TableEntry<<Rogue::SignalID,Rogue::SignalConnection[]>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native40</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;SignalID,SignalConnection[]&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--SignalID-Rogue--StringCACAOBCB"><h2>class TableEntry<<Rogue::SignalID,Rogue::String>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native18</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;SignalID,String&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--String-OPFunctionOPRogue--CommandLineParserCPCPCACAOBCB"><h2>class TableEntry<<Rogue::String,(Function(Rogue::CommandLineParser))>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native101</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;String,(Function(CommandLineParser))&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--String-Rogue--GitIgnoreSectionCACAOBCB"><h2>class TableEntry<<Rogue::String,Rogue::GitIgnoreSection>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native120</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;String,GitIgnoreSection&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--String-Rogue--GlobalIDCACAOBCB"><h2>class TableEntry<<Rogue::String,Rogue::GlobalID>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native26</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;String,GlobalID&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--String-Rogue--ObjectCACAOBCB"><h2>class TableEntry<<Rogue::String,Rogue::Object>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native98</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;String,Object&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--String-Rogue--SignalIDCACAOBCB"><h2>class TableEntry<<Rogue::String,Rogue::SignalID>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native17</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;String,SignalID&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--String-Rogue--StringCACAOBCB"><h2>class TableEntry<<Rogue::String,Rogue::String>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native42</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;String,String&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--Variant-Rogue--VariantCACAOBCB"><h2>class TableEntry<<Rogue::Variant,Rogue::Variant>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native7</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Variant,Variant&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOARogue--VariantEntry-Rogue--IntCACAOBCB"><h2>class TableEntry<<Rogue::VariantEntry,Rogue::Int>>[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native47</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;VariantEntry,Int&gt;&gt;</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TimestampedFileOBCB"><h2>class TimestampedFile[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native92</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="FileIO-Library-API#class-TimestampedFile-compound">TimestampedFile</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TypeInfoOBCB"><h2>class TypeInfo[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native8</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-UnixConsoleMouseEventTypeOBCB"><h2>class UnixConsoleMouseEventType[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native52</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-VariantOBCB"><h2>class Variant[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native6</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-VariantEntryOBCB"><h2>class VariantEntry[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native48</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-WAVChannelOBCB"><h2>class WAVChannel[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native86</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#class-WAVChannel">WAVChannel</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-WAVFormatOBCB"><h2>class WAVFormat[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native87</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#enum-WAVFormat">WAVFormat</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-XMLOBCB"><h2>class XML[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native89</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#class-XML">XML</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( &formatted )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>write( builder:<a href="Core-Library-API#class-String">String</a>, &formatted )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-XMLNodeTypeOBCB"><h2>class XMLNodeType[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native88</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#enum-XMLNodeType">XMLNodeType</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-ZipEntryOBCB"><h2>class ZipEntry[]</h2></a>

augments <a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">ListType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native93</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Codec-Library-API#class-ZipEntry-compound">ZipEntry</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


# ListLookupTable.rogue
<a name="class-ListLookupTableOAOA$KeyType-$ValueTypeCACA"><h2>class ListLookupTable<<$KeyType,$ValueType>></h2></a>

extends <a href="Collection-Library-API#class-TableKeyTypeValueType">[$KeyType:$ValueType[]]</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct position as entries are added or redefined. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( key:$KeyType, value:$ValueType )</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>add( other:<a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>contains( key:$KeyType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>remove( key:$KeyType, value:$ValueType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>set( key:$KeyType, value:$ValueType )</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


# ListRewriter.rogue
<a name="class-ListRewriterOAOA$DataTypeCACA-OBcompoundCB"><h2>class ListRewriter<<$DataType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-ListRewriterDataType-compound">ListRewriter&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [read_index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], [write_index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Collection-Library-API#class-ListRewriterDataType-compound">ListRewriter&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>write_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-ListRewriterDataType-compound">ListRewriter&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td>$DataType</td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ListRewriter&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


<a name="class-ListRewriterObjectOAOA$DataTypeCACA"><h2>class ListRewriterObject<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>write_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [read_index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], [write_index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td>$DataType</td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


# Node.rogue
<a name="class-NodeOAOA$ExtendedNodeTypeCACA"><h2>class Node<<$ExtendedNodeType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Collection-Library-API#class-IteratorPreferred-OBaspectCB">IteratorPreferred</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>last_child</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>next</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>parent</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( new_child:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>add&#95;next( new_sibling:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>apply( fn:Function($ExtendedNodeType) )</td><td></td><td>
Recursively traverse this node and all its children, calling fn(node) on each. </td></tr>
<tr>
<td>children()</td><td><a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>clear&#95;structure&#95;modified()</td><td></td><td></td></tr>
<tr>
<td>contains( node:$ExtendedNodeType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>detach( &preserve_next )</td><td>$ExtendedNodeType</td><td>
Detaches this node from its current parent and all of its siblings. <br><br>preserve_next <br>&nbsp;&nbsp;When true, this node's 'next' is not cleared. Nodes that are the head<br>&nbsp;&nbsp;sibling of a list can be added as children; this flag is used internally<br>&nbsp;&nbsp;to making sure a node is detached while not accidentally removing all<br>&nbsp;&nbsp;successive nodes.<br></td></tr>
<tr>
<td>discard( fn:Function($ExtendedNodeType)-&gt;Logical )</td><td>$ExtendedNodeType</td><td>
Discards (detaches) any node in this tree that match the query. fn(node) should return true to discard that node, false to keep it. Returns the original root or null if the root has been discarded. </td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>find( query_fn:Function($ExtendedNodeType)-&gt;Logical )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>has&#95;ancestor( ancestor:$ExtendedNodeType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>insert( new_child:$ExtendedNodeType, [before_index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>insert&#95;next( new_sibling:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>insert&#95;previous( new_sibling:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last&#95;sibling()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>locate( child:$ExtendedNodeType )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td>
Returns 0-based index of child in this node's children or else null. </td></tr>
<tr>
<td>node&#95;name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remove&#95;children()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove&#95;first()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove&#95;last()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove( child:$ExtendedNodeType )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove&#95;at( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>replace&#95;child( old_child:$ExtendedNodeType, new_child:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set( index:<a href="Core-Library-API#class-Int-primitive">Int</a>, node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;first( node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;last( node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;next( node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;parent( new_parent:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;structure&#95;modified( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>split()</td><td>(head:$ExtendedNodeType,tail:$ExtendedNodeType)</td><td>
Returns (head,tail) </td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-NodeIteratorOAOA$ExtendedNodeTypeCACA-OBcompoundCB"><h2>class NodeIterator<<$ExtendedNodeType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$ExtendedNodeType )</td><td><a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$ExtendedNodeType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">$ExtendedNodeType?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$ExtendedNodeType[]&gt;&gt;()</td><td>$ExtendedNodeType[]</td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td>$ExtendedNodeType[]</td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-NodeVisitorOAOA$ExtendedNodeTypeCACA"><h2>class NodeVisitor<<$ExtendedNodeType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on( node:$ExtendedNodeType )</td><td>$ExtendedNodeType</td><td>
Default handler - overload for specialized `node` types if desired. </td></tr>
<tr>
<td>on&#95;visit( node:$ExtendedNodeType )</td><td></td><td>
Overload this method to handle extended node types </td></tr>
<tr>
<td>visit( node:$ExtendedNodeType )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>visit&#95;children( node:$ExtendedNodeType )</td><td></td><td>
Overload this method to handle extended node types if desired </td></tr>
</table>


# Quicksort.rogue
<a name="class-QuicksortOAOA$DataTypeCACA"><h2>class Quicksort<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical, i1:<a href="Core-Library-API#class-Int-primitive">Int</a>, i2:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


# Set.rogue
<a name="class-SetOAOA$DataTypeCACA"><h2>class Set<<$DataType>></h2></a>

extends <a href="Collection-Library-API#class-TableKeyTypeValueType">[$DataType:$DataType]</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="Collection-Library-API#class-TableEntryDataTypeDataType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;,TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct position as entries are added or redefined. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>difference( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>intersection( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>operator&amp;( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator|( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>union( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
</table>


# ShakerSort.rogue
<a name="class-ShakerSortOAOA$DataTypeCACA"><h2>class ShakerSort<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>single&#95;forward&#95;pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>single&#95;forward&#95;pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i1:<a href="Core-Library-API#class-Int-primitive">Int</a>, i2:<a href="Core-Library-API#class-Int-primitive">Int</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns 'true' if any changes occur. </td></tr>
<tr>
<td>single&#95;reverse&#95;pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>single&#95;reverse&#95;pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i1:<a href="Core-Library-API#class-Int-primitive">Int</a>, i2:<a href="Core-Library-API#class-Int-primitive">Int</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns 'true' if any changes occur. </td></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


# Spreadsheet.rogue
<a name="class-Cell"><h2>class Cell</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>column</td><td><a href="Collection-Library-API#class-Column">Column</a></td><td></td></tr>
<tr>
<td>format</td><td><a href="Collection-Library-API#class-Format">Format</a></td><td></td></tr>
<tr>
<td>row</td><td><a href="Collection-Library-API#class-Row">Row</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( column:<a href="Collection-Library-API#class-Column">Column</a>, row:<a href="Collection-Library-API#class-Row">Row</a>, [value=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td></td><td></td></tr>
<tr>
<td>delete&#95;column()</td><td></td><td></td></tr>
<tr>
<td>delete&#95;row()</td><td></td><td></td></tr>
<tr>
<td>is&#95;empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print( builder:<a href="Core-Library-API#class-String">String</a>, [width=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &csv )</td><td></td><td></td></tr>
<tr>
<td>set&#95;value( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int64&gt;&gt;()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Column"><h2>class Column</h2></a>

extends <a href="Collection-Library-API#class-Header">Header</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cells</td><td><a href="Collection-Library-API#class-ListDataType">Cell[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>delete()</td><td></td><td></td></tr>
<tr>
<td>set( row_index:<a href="Core-Library-API#class-Int-primitive">Int</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-CSVParser"><h2>class CSVParser</h2></a>

extends <a href="Collection-Library-API#class-CSVScanner">CSVScanner</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>column</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>row</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>row_builder</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, csv:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, scanner:<a href="IO-Library-API#class-Scanner">Scanner</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;row()</td><td></td><td></td></tr>
<tr>
<td>on&#95;cell( content:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-CSVScanner"><h2>class CSVScanner</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>column</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>row</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( csv:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a> )</td><td></td><td></td></tr>
<tr>
<td>consume&#95;eol()</td><td></td><td></td></tr>
<tr>
<td>next&#95;is&#95;end&#95;of&#95;cell()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next&#95;is&#95;eol()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;row()</td><td></td><td></td></tr>
<tr>
<td>on&#95;table()</td><td></td><td></td></tr>
<tr>
<td>on&#95;cell( content:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;quoted&#95;content()</td><td></td><td></td></tr>
<tr>
<td>read&#95;regular&#95;content()</td><td></td><td></td></tr>
<tr>
<td>scan&#95;cell()</td><td></td><td></td></tr>
<tr>
<td>scan&#95;row()</td><td></td><td></td></tr>
<tr>
<td>scan&#95;table()</td><td></td><td></td></tr>
</table>


<a name="class-Format"><h2>class Format</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>GENERAL</td><td><a href="Collection-Library-API#class-GeneralFormat">GeneralFormat</a></td><td></td></tr>
<tr>
<td>MONEY</td><td><a href="Collection-Library-API#class-MoneyFormat">MoneyFormat</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Collection-Library-API#class-Format">Format</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>parse( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, builder:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-GeneralFormat"><h2>class GeneralFormat</h2></a>

extends <a href="Collection-Library-API#class-Format">Format</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, builder:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Header"><h2>class Header</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cells</td><td><a href="Collection-Library-API#class-ListDataType">Cell[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>add( cell:<a href="Collection-Library-API#class-Cell">Cell</a> )</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>find( query:Function(Cell)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Cell?</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Collection-Library-API#class-Cell">Cell</a></td><td></td></tr>
<tr>
<td>get( query:Function(Cell)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">Cell[]</a></td><td></td></tr>
</table>


<a name="class-MoneyFormat"><h2>class MoneyFormat</h2></a>

extends <a href="Collection-Library-API#class-Format">Format</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>parse( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, builder:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Row"><h2>class Row</h2></a>

extends <a href="Collection-Library-API#class-Header">Header</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cells</td><td><a href="Collection-Library-API#class-ListDataType">Cell[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>delete()</td><td></td><td></td></tr>
<tr>
<td>set( column_index:<a href="Core-Library-API#class-Int-primitive">Int</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Spreadsheet"><h2>class Spreadsheet</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>columns</td><td><a href="Collection-Library-API#class-ListDataType">Column[]</a></td><td></td></tr>
<tr>
<td>rows</td><td><a href="Collection-Library-API#class-ListDataType">Row[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( csv:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( csv_file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>add&#95;column()</td><td><a href="Collection-Library-API#class-Column">Column</a></td><td></td></tr>
<tr>
<td>add&#95;row()</td><td><a href="Collection-Library-API#class-Row">Row</a></td><td></td></tr>
<tr>
<td>add&#95;column( values:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Collection-Library-API#class-Column">Column</a></td><td></td></tr>
<tr>
<td>add&#95;row( values:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Collection-Library-API#class-Row">Row</a></td><td></td></tr>
<tr>
<td>delete&#95;column( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>delete&#95;row( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>get( column:<a href="Core-Library-API#class-Int-primitive">Int</a>, row:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>save( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>set( column:<a href="Core-Library-API#class-Int-primitive">Int</a>, row:<a href="Core-Library-API#class-Int-primitive">Int</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;csv()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Table.rogue
<a name="class-OBRogue--Variant-Rogue--VariantCB"><h2>class [Rogue::Variant:Rogue::Variant]</h2></a>

augments <a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Collection-Library-API#class-TableType-OBaspectCB">TableType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="Collection-Library-API#class-TableEntryRogueVariantRogueVariant">TableEntry&lt;&lt;Variant,Variant&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>force_string_keys</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;Variant,Variant&gt;&gt;,TableEntry&lt;&lt;Variant,Variant&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct position as entries are added or redefined. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( other:<a href="Collection-Library-API#class-RogueVariantRogueVariant">[Variant:Variant]</a> )</td><td></td><td></td></tr>
<tr>
<td>find( key:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>set( key:<a href="Core-Library-API#class-Variant-compound">Variant</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-TableOAOA$KeyType-$ValueTypeCACA"><h2>class Table<<$KeyType,$ValueType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Collection-Library-API#class-TableType-OBaspectCB">TableType</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct position as entries are added or redefined. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( bin_count:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>init( other:<a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>add( other:<a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>at( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>contains( key:$KeyType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( query:Function($ValueType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>discard( query:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;on&#95;change( key:$KeyType )</td><td></td><td></td></tr>
<tr>
<td>entries()</td><td><a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound. </td></tr>
<tr>
<td>entry&#95;at( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>find( key:$KeyType )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first()</td><td>$ValueType</td><td></td></tr>
<tr>
<td>first( query:Function($ValueType)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">$ValueType?</a></td><td></td></tr>
<tr>
<td>get( key:$KeyType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>get( key:$KeyType, default_value:$ValueType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>get( query:Function($ValueType)-&gt;Logical )</td><td>$ValueType[]</td><td></td></tr>
<tr>
<td>is&#95;empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keys()</td><td><a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound. </td></tr>
<tr>
<td>locate( query:Function($ValueType)-&gt;Logical )</td><td>$KeyType[]</td><td></td></tr>
<tr>
<td>map&lt;&lt;$NewTableType&gt;&gt;( [fn=null:Function($KeyType,$ValueType,$NewTableType)] )</td><td>$NewTableType</td><td></td></tr>
<tr>
<td>on&#95;change( key:$KeyType, signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>random()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remove( entry:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remove( key:$KeyType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>remove( query:Function($ValueType)-&gt;Logical )</td><td>$ValueType[]</td><td>
Returns the list of values that pass the query function while removing them from this table. </td></tr>
<tr>
<td>remove&#95;at( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>reverse&#95;entries()</td><td><a href="Collection-Library-API#class-TableReverseEntriesIteratorKeyTypeValueType-compound">TableReverseEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound. </td></tr>
<tr>
<td>set( key:$KeyType, value:$ValueType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;sort&#95;function( sort_function:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>sort( compare_fn:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>sorted( compare_fn:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td>$ValueType[]</td><td></td></tr>
<tr>
<td>values()</td><td><a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound. </td></tr>
</table>


<a name="class-TableEntriesIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h2>class TableEntriesIterator<<$KeyType,$ValueType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]&gt;&gt;( [result=null:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a>] )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>to&#95;list( [result=null:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a>] )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOA$KeyType-$ValueTypeCACA"><h2>class TableEntry<<$KeyType,$ValueType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>adjacent_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
next entry in bin - same hash code after masking </td></tr>
<tr>
<td>hash</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>key</td><td>$KeyType</td><td></td></tr>
<tr>
<td>next_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
next entry in order - could be totally different hash </td></tr>
<tr>
<td>on_change</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
<tr>
<td>previous_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
previous entry in order </td></tr>
<tr>
<td>value</td><td>$ValueType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( _key:$KeyType, _value:$ValueType, _hash:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-TableKeysIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h2>class TableKeysIterator<<$KeyType,$ValueType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$KeyType</td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$KeyType</td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td>$KeyType</td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">$KeyType?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$KeyType[]&gt;&gt;( [result=null:$KeyType[]] )</td><td>$KeyType[]</td><td></td></tr>
<tr>
<td>to&#95;list( [result=null:$KeyType[]] )</td><td>$KeyType[]</td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-TableReverseEntriesIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h2>class TableReverseEntriesIterator<<$KeyType,$ValueType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-TableReverseEntriesIteratorKeyTypeValueType-compound">TableReverseEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableReverseEntriesIteratorKeyTypeValueType-compound">TableReverseEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableReverseEntriesIteratorKeyTypeValueType-compound">TableReverseEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TableReverseEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]&gt;&gt;( [result=null:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a>] )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>to&#95;list( [result=null:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a>] )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-TableType-OBaspectCB"><h2>class TableType [aspect]</h2></a>


<a name="class-TableValuesIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h2>class TableValuesIterator<<$KeyType,$ValueType>> [compound]</h2></a>

augments <a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$ValueType</td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td>$ValueType</td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">$ValueType?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$ValueType[]&gt;&gt;( [result=null:$ValueType[]] )</td><td>$ValueType[]</td><td></td></tr>
<tr>
<td>to&#95;list( [result=null:$ValueType[]] )</td><td>$ValueType[]</td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Timsort.rogue
<a name="class-TimsortOAOA$DataTypeCACA"><h2>class Timsort<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>gallop_threshold</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>runs</td><td><a href="Collection-Library-API#class-Span">Span[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
</table>


# Wiring.rogue
<a name="routine-wiringOAOA$TypeCACAOPCP"><h2>routine wiring&lt;&lt;$Type&gt;&gt;()</h2></a>



<a name="class-WiringManager-OBsingletonCB"><h2>class WiringManager [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>wires</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[String:Object]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>wiring&lt;&lt;$Type&gt;&gt;()</td><td>$Type</td><td></td></tr>
</table>


