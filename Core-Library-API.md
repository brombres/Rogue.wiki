<a name="Core"><h1>Core</h1></a>

## Boxed.rogue
<a name="class-Boxed"><h3>class Boxed</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>size()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-BoxedOAOA$DataTypeCACA"><h3>class Boxed<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Boxed">Boxed</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<$DataType>>()</td><td>$DataType</td><td></td></tr>
</table>


## Dim.rogue
<a name="routine-DimOAOA$DataTypeCACAOP-n-Int---CP"><h3>routine Dim<<$DataType>>( n:Int32 )</h3></a>



## Exception.rogue
<a name="class-AssertionError"><h3>class AssertionError</h3></a>

extends <a href="Core-Library-API#class-Exception">Exception</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


<a name="class-Error"><h3>class Error</h3></a>

extends <a href="Core-Library-API#class-Exception">Exception</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


<a name="class-Exception"><h3>class Exception</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>display( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( message:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>display()</td><td></td><td></td></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-IOError"><h3>class IOError</h3></a>

extends <a href="Core-Library-API#class-Error">Error</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


<a name="class-OutOfBoundsError"><h3>class OutOfBoundsError</h3></a>

extends <a href="Core-Library-API#class-Error">Error</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( message:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UnsupportedOperationError"><h3>class UnsupportedOperationError</h3></a>

extends <a href="Core-Library-API#class-Error">Error</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( operation_name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## Global.rogue
<a name="class-Global-OBsingletonCB"><h3>class Global [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">class BufferedPrintWriter<<$buffer>> [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call_exit_functions()</td><td></td><td>
Called by the native layer when the program is ending normally or exitingdue to a System.exit(Int32) call.Ensure these functions won't be called multiple times</td></tr>
<tr>
<td>on_control_c( signum:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>on_segmentation_fault( signum:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>exit_functions</td><td><a href="#class-ListDataType">(Function())[]</a></td><td></td></tr>
<tr>
<td>global_output_buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>log</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>output</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>configure_standard_output()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>abs( n:<a href="Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>is_even( n:<a href="Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_odd( n:<a href="Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_exit( fn:Function() )</td><td></td><td></td></tr>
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


## MacOS.rogue
<a name="class-MacOS-OBsingletonCB"><h3>class MacOS [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>decode_bitmap( encoded_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>encode_bitmap( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, type:<a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_bmp_bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_gif_bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_jpeg2000_bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_jpeg_bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_png_bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_tiff_bytes( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


## Object.rogue
<a name="class-Object"><h3>class Object</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>__type_name( type_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>module_name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>object_id()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type_info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>type_info_index()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>type_name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>write_json( builder:<a href="Core-Library-API#class-String">String</a>, &formatted, &omit_commas )</td><td></td><td></td></tr>
</table>


## ObjectPool.rogue
<a name="class-ObjectPoolOAOA$DataTypeCACA-OBsingletonCB"><h3>class ObjectPool<<$DataType>> [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>available</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on_use()</td><td>$DataType</td><td></td></tr>
<tr>
<td>on_end_use( object:$DataType )</td><td></td><td>
override with desired object cleanup</td></tr>
</table>


## Optional.rogue
<a name="class-OptionalOAOA$DataTypeCACA-OBcompoundCB"><h3>class Optional<<$DataType>> [compound]</h3></a>

incorporates <a href="Core-Library-API#class-OptionalType-OBaspectCB">class OptionalType [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>create( value:$DataType, [exists=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>create_from( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>exists</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>value</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;$DataType?&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-OptionalType-OBaspectCB"><h3>class OptionalType [aspect]</h3></a>


## Poolable.rogue
<a name="class-Poolable-OBaspectCB"><h3>class Poolable [aspect]</h3></a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on_return_to_pool()</td><td></td><td></td></tr>
</table>


## Primitives.rogue
<a name="class-Byte-OBprimitiveCB"><h3>class Byte [primitive]</h3></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">class CommonPrimitiveMethods<<$DataType>> [aspect]</a>
#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>minimum_bits()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>signed()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Byte-primitive">Byte</a>, high:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>clamped_high( high:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>clamped_low( low:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>operator:>>:( bits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>or_larger( other:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>or_smaller( other:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( [digits=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Character-OBprimitiveCB"><h3>class Character [primitive]</h3></a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_alphanumeric()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_base64_digit()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_letter()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_lowercase()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_uppercase()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>minimum_bits()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_base64_value()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to_lowercase()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to_uppercase()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>equals( other:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_identifier( [additional_characters="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_identifier_start( [additional_characters="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_number( [base=10:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator:>>:( bits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>print_escaped_ascii( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>], [writer=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( [digits=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_escaped_ascii( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_number( [base=10:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB"><h3>class CommonPrimitiveMethods<<$DataType>> [aspect]</h3></a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td>$DataType</td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sign()</td><td>$DataType</td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>clamped( low:$DataType, high:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>clamped_high( high:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>clamped_low( low:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>or_larger( other:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>or_smaller( other:$DataType )</td><td>$DataType</td><td></td></tr>
</table>


<a name="class-Int---OBprimitiveCB"><h3>class Int32 [primitive]</h3></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">class CommonPrimitiveMethods<<$DataType>> [aspect]</a>
#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>minimum_bits()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>real_bits()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>th()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns Nst, Nnd, Nrd, Nth as appropriateExample:<br>&nbsp;&nbsp;local n = 23<br>&nbsp;&nbsp;println n.th  # 23rd<br></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_power_of_2()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, high:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clamped_high( high:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clamped_low( low:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator:>>:( bits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>or_larger( other:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>or_smaller( other:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>print_power_of_2( base:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, digits:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, b:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Returns the progress of this number along the interval from a to b.Examples:<br>&nbsp;&nbsp;2.progress(1,5) -&gt; 0.25<br>&nbsp;&nbsp;2.progress(5,1) -&gt; 0.75<br></td></tr>
<tr>
<td>rol( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>ror( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int64>>( unsigned:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( [digits=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_digit( &base64 )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


<a name="class-Int---OBprimitiveCB"><h3>class Int64 [primitive]</h3></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">class CommonPrimitiveMethods<<$DataType>> [aspect]</a>
#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>minimum_bits()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>real_bits()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, high:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>clamped_high( high:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>clamped_low( low:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a>, [bits=64:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt<br>&nbsp;&nbsp;C-esque "[attributes][N]" - attributes must come before optional "N"<br>&nbsp;&nbsp;but can otherwise be in any order.<br><br>&nbsp;&nbsp;'N' - Minimum digits<br><br>&nbsp;&nbsp;'$' - Use base 16.<br>&nbsp;&nbsp;'%' - Use base 2.<br>&nbsp;&nbsp;'+' - Always add leading +/- sign in base 10.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number in base 10.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces<br>&nbsp;&nbsp;',' - Add commas in base 10.<br></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>operator:>>:( bits:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>or_larger( other:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>or_smaller( other:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>print_power_of_2( base:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, digits:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, b:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Returns the progress of this number along the interval from a to b.Examples:<br>&nbsp;&nbsp;1.progress(1,5) -&gt; 0.00<br>&nbsp;&nbsp;2.progress(1,5) -&gt; 0.25<br>&nbsp;&nbsp;3.progress(1,5) -&gt; 0.50<br>&nbsp;&nbsp;4.progress(1,5) -&gt; 0.75<br>&nbsp;&nbsp;5.progress(1,5) -&gt; 1.00<br>&nbsp;&nbsp;2.progress(5,1) -&gt; 0.75<br></td></tr>
<tr>
<td>rol( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>ror( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( [digits=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Logical-OBprimitiveCB"><h3>class Logical [primitive]</h3></a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-PrimitiveFormat-OBcompoundCB"><h3>class PrimitiveFormat [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a></td><td></td></tr>
<tr>
<td>create( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, d:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, sign:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, spaces:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, zeros:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, commas:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, binary:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, hex:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>binary</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>commas</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>d</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>hex</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>n</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sign</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>spaces</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>zeros</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>fill()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;PrimitiveFormat&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>subset( &n, &sign, &spaces, &zeros, &commas )</td><td><a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a></td><td></td></tr>
</table>


<a name="class-Real---OBprimitiveCB"><h3>class Real32 [primitive]</h3></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">class CommonPrimitiveMethods<<$DataType>> [aspect]</a>
#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>acos()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>asin()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>atan()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>ceiling()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>exp()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>integer_bits()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_infinite()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true for positive OR negative infinity</td></tr>
<tr>
<td>is_NaN()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>log()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>log10()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>log2()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>atan2( x:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Equivalent to atan2(this,x)</td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, high:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>clamped_high( high:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>clamped_low( low:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt<br>&nbsp;&nbsp;C-esque "[attributes][N][.][D]" - attributes must come before<br>&nbsp;&nbsp;optional "N.D" but can otherwise be in any order.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces<br>&nbsp;&nbsp;',' - Add commas.<br></td></tr>
<tr>
<td>is_string_accurate_at( decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, b:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Assumes this Real32 is a progress value in the 0.0 to 1.0 range.Returns the position from 'a' to 'b' based on this progress.</td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, b:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Assumes this Real32 is a progress value in the 0.0 to 1.0 range.Returns the position from 'a' to 'b' based on this progress.</td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>or_larger( other:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>or_smaller( other:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Real---OBprimitiveCB"><h3>class Real64 [primitive]</h3></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">class CommonPrimitiveMethods<<$DataType>> [aspect]</a>
#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>acos()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>asin()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>atan()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>ceiling()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>exp()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>integer_bits()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>is_infinite()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true for positive OR negative infinity</td></tr>
<tr>
<td>is_NaN()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>log()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>log10()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>log2()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>atan2( x:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Equivalent to atan2(this,x)</td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, high:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>clamped_high( high:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>clamped_low( low:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt<br>&nbsp;&nbsp;C-esque "[attributes][N][.][D]" - attributes must come before<br>&nbsp;&nbsp;optional "N.D" but can otherwise be in any order.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces<br>&nbsp;&nbsp;',' - Add commas.<br></td></tr>
<tr>
<td>is_string_accurate_at( decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Graphics-Library-API#class-Color-compound">Color</a>, b:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, b:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Assumes this Real64 is a progress value in the 0.0 to 1.0 range.Returns the position from 'a' to 'b' based on this progress.</td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, b:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Assumes this Real64 is a progress value in the 0.0 to 1.0 range.Returns the position from 'a' to 'b' based on this progress.</td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>or_larger( other:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>or_smaller( other:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


## Process.rogue
<a name="class-PosixProcess"><h3>class PosixProcess</h3></a>

extends <a href="Core-Library-API#class-Process">Process</a>


Mac/Linux version loosely based on:https://stackoverflow.com/questions/13893085/posix-spawnp-and-piping-child-output-to-a-string/27328610
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>args</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>input_writer</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>is_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( args:<a href="Collection-Library-API#class-String">String[]</a>, &readable, &writable, is_blocking:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, &env )</td><td></td><td></td></tr>
<tr>
<td>init( cmd:<a href="Core-Library-API#class-String">String</a>, &readable, &writable, is_blocking:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, &env )</td><td></td><td></td></tr>
<tr>
<td>finish()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>is_finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>launch( &readable, &writable, &env )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>update_io( &poll_blocks )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if we should keep updating</td></tr>
</table>


<a name="class-PosixProcessReader"><h3>class PosixProcessReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fd_reader</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>process</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( process:<a href="Core-Library-API#class-Process">Process</a>, fd:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Core-Library-API#class-PosixProcessReader">PosixProcessReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Byte[]>>()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Process"><h3>class Process</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( args:<a href="Collection-Library-API#class-String">String[]</a>, readable:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, writable:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, is_blocking:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, env:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
<tr>
<td>create( cmd:<a href="Core-Library-API#class-String">String</a>, readable:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, writable:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, is_blocking:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, env:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
<tr>
<td>run( args:<a href="Collection-Library-API#class-String">String[]</a>, env:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, writable:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, echo:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>run( cmd:<a href="Core-Library-API#class-String">String</a>, env:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, writable:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, echo:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>run( process:<a href="Core-Library-API#class-Process">Process</a> )</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>args</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>input_writer</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>is_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>error_bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exit_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>finish()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>is_finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_running()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>output_bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>run()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>launch( &readable, &writable, &env )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>update_io( &poll_blocks )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ProcessEchoer"><h3>class ProcessEchoer</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error_buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>output_buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>process</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( process:<a href="Core-Library-API#class-Process">Process</a> )</td><td></td><td></td></tr>
<tr>
<td>run()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>update_io()</td><td></td><td></td></tr>
</table>


<a name="class-ProcessResult"><h3>class ProcessResult</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( exit_code:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, output_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a>, error_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>error_string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>output_string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>success()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-WindowsProcess"><h3>class WindowsProcess</h3></a>

extends <a href="Core-Library-API#class-Process">Process</a>


Based on:https://msdn.microsoft.com/en-us/library/windows/desktop/ms682499(v=vs.85).aspx
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>arg_string_utf16</td><td><a href="Codec-Library-API#class-UTF16String">UTF16String</a></td><td>
arg_string_utf16 must be kept for the duration of the process; allowing itto be GC'd can crash the process</td></tr>
<tr>
<td>args</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>input_writer</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>is_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>process_created</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( args:<a href="Collection-Library-API#class-String">String[]</a>, &readable, &writable, is_blocking:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, &env )</td><td></td><td></td></tr>
<tr>
<td>init( cmd:<a href="Core-Library-API#class-String">String</a>, &readable, &writable, is_blocking:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, &env )</td><td></td><td>
On Windows a cmd like:           "space separated.exe" "arg"Must be wrapped in extra quotes: ""space separated.exe" "arg""</td></tr>
<tr>
<td>finish()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>is_finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>update_io()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if we should keep updating</td></tr>
<tr>
<td>launch( &readable, &writable, &env )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-WindowsProcessReader"><h3>class WindowsProcessReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>fill_buffer()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Core-Library-API#class-WindowsProcessReader">WindowsProcessReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Byte[]>>()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-WindowsProcessWriter"><h3>class WindowsProcessWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>close_pipe()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Core-Library-API#class-WindowsProcessWriter">WindowsProcessWriter</a></td><td></td></tr>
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


## Promise.rogue
<a name="class-PromiseHandler-OBcompoundCB"><h3>class PromiseHandler [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( on_success:Function(Value)-&gt;Value, on_failure:Function(Exception)-&gt;Value )</td><td><a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>on_failure</td><td>Function(Exception)-&gt;Value</td><td></td></tr>
<tr>
<td>on_success</td><td>Function(Value)-&gt;Value</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;PromiseHandler&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="enum-PromiseState"><h3>enum PromiseState</h3></a>


#### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>PENDING</td><td>0</td><td></td></tr>
<tr>
<td>RESOLVED</td><td>1</td><td></td></tr>
<tr>
<td>REJECTED</td><td>2</td><td></td></tr>
</table>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">PromiseState[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td></td></tr>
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
<td>operator==( other:<a href="Core-Library-API#enum-PromiseState">PromiseState</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-Promise"><h3>class Promise</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>handler( on_success:Function(Value)-&gt;Value, on_failure:Function(Exception)-&gt;Value )</td><td><a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>handlers</td><td><a href="#class-ListDataType">PromiseHandler[]</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>state</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( callback:Function((Function(Value)-&gt;Value)) )</td><td></td><td></td></tr>
<tr>
<td>init( callback:Function((Function(Value)-&gt;Value),(Function(Exception)-&gt;Value)) )</td><td></td><td></td></tr>
<tr>
<td>execute_handlers()</td><td></td><td></td></tr>
<tr>
<td>is_pending()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_rejected()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_resolved()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>rejector()</td><td>Function(Exception)-&gt;Value</td><td></td></tr>
<tr>
<td>resolver()</td><td>Function(Value)-&gt;Value</td><td></td></tr>
<tr>
<td>finally( callback:Function()-&gt;Value )</td><td><a href="Core-Library-API#class-Promise">Promise</a></td><td></td></tr>
<tr>
<td>on_catch( on_failure:Function(Exception)-&gt;Value )</td><td><a href="Core-Library-API#class-Promise">Promise</a></td><td></td></tr>
<tr>
<td>reject( error:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td></td><td></td></tr>
<tr>
<td>resolve( result:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>then( on_success:Function(Value)-&gt;Value, on_failure:Function(Exception)-&gt;Value )</td><td><a href="Core-Library-API#class-Promise">Promise</a></td><td></td></tr>
</table>


## Range.rogue
<a name="class-RangeDownToOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeDownTo<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToDataType-compound">RangeDownTo&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeDownTo&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToDataType-compound">RangeDownTo&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeDownToGreaterThanOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeDownToGreaterThan<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToGreaterThanDataType-compound">RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToGreaterThanDataType-compound">RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeDownToGreaterThanIteratorOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeDownToGreaterThanIterator<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeDownToIteratorOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeDownToIterator<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeDownToIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeUpToOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeUpTo<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToDataType-compound">RangeUpTo&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeUpTo&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToDataType-compound">RangeUpTo&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeUpToIteratorOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeUpToIterator<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeUpToIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeUpToLessThanOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeUpToLessThan<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToLessThanDataType-compound">RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToLessThanDataType-compound">RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-RangeUpToLessThanIteratorOAOA$DataTypeCACA-OBcompoundCB"><h3>class RangeUpToLessThanIterator<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<$DataType[]>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## Span.rogue
<a name="class-Span-OBcompoundCB"><h3>class Span [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Span-compound">Span</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>i2()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>limit()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;Span&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-Span-compound">Span</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## StackTrace.rogue
<a name="class-StackTrace"><h3>class StackTrace</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>frames</td><td><a href="#class-ListDataType">StackTraceFrame[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>display()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filename( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>line( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>procedure( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-StackTraceFrame-OBcompoundCB"><h3>class StackTraceFrame [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( procedure:<a href="Core-Library-API#class-String">String</a>, filename:<a href="Core-Library-API#class-String">String</a>, line:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-StackTraceFrame-compound">StackTraceFrame</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>filename</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>procedure</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;StackTraceFrame&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-StackTraceFrame-compound">StackTraceFrame</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( left_w:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right_w:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


## String.rogue
<a name="class-String"><h3>class String</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>, <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>create( data:<a href="#class-ListDataType">Character[]</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exists( string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false if the string is null or empty; otherwise returns true.</td></tr>
<tr>
<td>operator*( left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator*( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator/( prefix:<a href="Core-Library-API#class-String">String</a>, suffix:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator<>( a:<a href="Core-Library-API#class-String">String</a>, b:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator==( a:<a href="Core-Library-API#class-String">String</a>, b:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>at_newline</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
in whole characters</td></tr>
<tr>
<td>cursor_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
in characters</td></tr>
<tr>
<td>cursor_offset</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
in bytes</td></tr>
<tr>
<td>data</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>hash_code</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>indent</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_ascii</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
makes indexing easier if true</td></tr>
<tr>
<td>is_immutable</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( _data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
'_data' must be valid UTF-8.</td></tr>
<tr>
<td>init( byte_capacity:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( character:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>byte_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>capacity()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>capitalized()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>decode_base64()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>extract_indentation()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string consisting of this string's leading spaces and tabs.</td></tr>
<tr>
<td>first()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_integer()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_number()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_real()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-StringIterator-compound">StringIterator</a></td><td></td></tr>
<tr>
<td>last()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>on_return_to_pool()</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="Core-Library-API#class-StringReader">StringReader</a></td><td></td></tr>
<tr>
<td>remove_first()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>remove_last()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>reverse()</td><td></td><td>
Reverses the characters in this mutable String.</td></tr>
<tr>
<td>reversed()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>split()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Splits the string on whitespace</td></tr>
<tr>
<td>to<<Rogue::Byte[]>>()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Character[]>>()</td><td><a href="#class-ListDataType">Character[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Real32>>()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Real64>>()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_lowercase()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_plain_ascii()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Converts or strips any non-ASCII Unicode.- Converts letters with diacritical marks to plain ASCII letters (ä -&gt; a).- Converts some other letter-like symbols into letters.- Strips out any other characters with Unicode values greater than 127.</td></tr>
<tr>
<td>to_uppercase()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_utf8()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>trimmed()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Trim white spaces on both ends</td></tr>
<tr>
<td>after( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns the substring of this string that occurs afterthe given index.<br><br>Equivalent to `from(index+1)`.</td></tr>
<tr>
<td>after_any( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_any( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_prefix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after_prefix( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>appending( other:<a href="Core-Library-API#class-String">String</a>, [spacer=" ":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
If this string is empty then 'other' is returned.Otherwise, 'this+spacer+other' is returned.</td></tr>
<tr>
<td>before( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns the substring of this string that occur beforethe given index.<br><br>Equivalent to ''leftmost(index)''.</td></tr>
<tr>
<td>before_first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before_first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before_last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before_last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before_suffix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before_suffix( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>begins_with( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>begins_with( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>byte( byte_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>centered( spaces:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [fill=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clipped( &left=0, &right=0 )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>compare_to( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>contains( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( substring:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains_at( substring:<a href="Core-Library-API#class-String">String</a>, at_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains_pattern( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this string contains the pattern "*&lt;pattern&gt;*" - in other words any number of characterscan come before and after the matching pattern.<br><br>The pattern is matched literally apart from the following special sequences and behavior:<br>&nbsp;&nbsp;*    - Matches any number of characters.<br>&nbsp;&nbsp;?    - Matches any single character.<br>&nbsp;&nbsp;$    - Like '*' but discards leading whitespace; is used as a marker in extract_string(s).<br>&nbsp;&nbsp;$(I) - Matches an integer character sequence.<br>&nbsp;&nbsp;$(R) - Matches a real number character sequence.<br>&nbsp;&nbsp;$(#) - Matches a single digit 0-9<br>&nbsp;&nbsp;$($) - Matches a single literal '$'.<br>&nbsp;&nbsp;' '  - A space matches 1 or more spaces and tabs.<br><br>Finally, extra whitespace in this string that isn't matched in the pattern string is ignored as longas the whitespace doesn't have alphanumeric characters on both sides.<br><br>For example, "a += c".contains_pattern("a+=c") -&gt; trueFor example, "a b c".contains_pattern("abc") -&gt; false</td></tr>
<tr>
<td>count( look_for:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count( look_for:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>discard_from( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>ends_with( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ends_with( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>equals( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>extract_string( format:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Extracts the string corresponding to the first '$' marker in the given format pattern.<br><br>The format pattern is matched literally apart from the following special sequences and behavior:<br>&nbsp;&nbsp;*    - Matches any number of characters.<br>&nbsp;&nbsp;?    - Matches any single character.<br>&nbsp;&nbsp;$    - Like '*' but discards leading whitespace; is used as a marker in extract_string(s).<br>&nbsp;&nbsp;$(I) - Matches an integer character sequence.<br>&nbsp;&nbsp;$(R) - Matches a real number character sequence.<br>&nbsp;&nbsp;$(#) - Matches a single digit 0-9<br>&nbsp;&nbsp;$($) - Matches a single literal '$'.<br>&nbsp;&nbsp;' '  - A space matches 1 or more spaces and tabs.<br><br>Finally, extra whitespace in this string that isn't matched in the pattern string is ignored as longas the whitespace doesn't have alphanumeric characters on both sides.<br><br>EXAMPLE<br>&nbsp;&nbsp;println "&lt;tag name='abc'/&gt;".extract_string( "*'$'*" )<br>&nbsp;&nbsp;# prints: abc<br></td></tr>
<tr>
<td>extract_strings( format:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Extracts multiple strings, each corresponding to a '$' marker in the format pattern.See extract_string() for additional details.<br><br>EXAMPLE<br>&nbsp;&nbsp;println "position = (x,4)".extract_strings( "*($,$)" )<br>&nbsp;&nbsp;# prints: [x,4]<br></td></tr>
<tr>
<td>extract_strings( format:<a href="Core-Library-API#class-String">String</a>, results:<a href="Collection-Library-API#class-String">String[]</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>from( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from_first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from_first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from_last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from_last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>indented( spaces:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>insert( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>justified( spaces:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [fill=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>leftmost( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>leftmost_common_substring_count( other:<a href="Core-Library-API#class-String">String</a>, max_count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>locate( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, optional_i1:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate( other:<a href="Core-Library-API#class-String">String</a>, optional_i1:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, starting_index:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_last( other:<a href="Core-Library-API#class-String">String</a>, starting_index:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_nth( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, optional_i1:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td>
n=1 finds the first match from the left side (or optional first index), etc.</td></tr>
<tr>
<td>locate_nth( other:<a href="Core-Library-API#class-String">String</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, optional_i1:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td>
n=1 finds the first match from the left side (or optional first index), etc.</td></tr>
<tr>
<td>locate_nth_last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, optional_i1:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td>
n=1 finds the first match from the right side (or optional first index), etc.</td></tr>
<tr>
<td>locate_nth_last( other:<a href="Core-Library-API#class-String">String</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, optional_i1:<a href="#class-OptionalDataType-compound">Int32?</a>, &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td>
n=1 finds the first match from the right side (or optional first index), etc.</td></tr>
<tr>
<td>locate_pattern( pattern:<a href="Core-Library-API#class-String">String</a>, [i1=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &ignore_case )</td><td><a href="#class-OptionalDataType-compound">Span?</a></td><td>
EXAMPLE<br>&nbsp;&nbsp;"ab cd ef gh ij".locate_pattern("cd $ gh") -&gt; Span(3,8)<br></td></tr>
<tr>
<td>matches_pattern( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this string matches the given pattern.<br><br>The pattern is matched literally apart from the following special sequences and behavior:<br>&nbsp;&nbsp;*    - Matches any number of characters.<br>&nbsp;&nbsp;?    - Matches any single character.<br>&nbsp;&nbsp;$    - Like '*' but discards leading whitespace; is used as a marker in extract_string(s).<br>&nbsp;&nbsp;$(I) - Matches an integer character sequence.<br>&nbsp;&nbsp;$(R) - Matches a real number character sequence.<br>&nbsp;&nbsp;$(#) - Matches a single digit 0-9<br>&nbsp;&nbsp;$($) - Matches a single literal '$'.<br>&nbsp;&nbsp;' '  - A space matches 1 or more spaces and tabs.<br><br>Finally, extra whitespace in this string that isn't matched in the pattern string is ignored as longas the whitespace doesn't have alphanumeric characters on both sides.<br><br>For example, "a += c".matches_pattern("a+=c") -&gt; trueFor example, "a b c".matches_pattern("abc") -&gt; false</td></tr>
<tr>
<td>pluralized( quantity:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a pluralized form of this string.<br><br>This string may be of the form "singlar" or "singlar/plural",where both singular and plural parts may contain a "#"to indicate where the given ''quantity'' should be inserted.<br><br>If the string only contains the "singular" part, first asubstring of the form "(s)" or "(es)" (etc.) is looked for.If that exists, it is included in the result if the stringis plural and omitted if the string is singular.<br><br>If there is no "(s)" (etc.) then either "s" or "es" isinserted after the last letter - "es" is used only when thelast letter is an "s" already.<br><br>Examples:<br><br>&nbsp;&nbsp;"cat".pluralized(1)   # returns: cat<br>&nbsp;&nbsp;"cat".pluralized(2)   # returns: cats<br>&nbsp;&nbsp;"My # glass.".pluralized(1)  # returns: My 1 glass.<br>&nbsp;&nbsp;"My # glass.".pluralized(2)  # returns: My 2 glasses.<br>&nbsp;&nbsp;"a thief./# thieves".pluralized(1)   # returns: a thief.<br>&nbsp;&nbsp;"a thief./# thieves".pluralized(40)  # returns: 40 thieves.<br>&nbsp;&nbsp;"# match(es) found".pluralized(1)    # returns: 1 match found<br>&nbsp;&nbsp;"# match(es) found".pluralized(0)    # returns: 0 matches found<br></td></tr>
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
<td>print( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="StandardMacros-Library-API#class-RogueConstCharPointer-compound">RogueConstCharPointer</a> )</td><td></td><td></td></tr>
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
<td>replacing( look_for:<a href="Core-Library-API#class-Character-primitive">Character</a>, replace_with:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>replacing( look_for:<a href="Core-Library-API#class-Character-primitive">Character</a>, replace_with:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a modified string where all instances of''look_for'' are replaced with ''replace_with''.</td></tr>
<tr>
<td>replacing( look_for:<a href="Core-Library-API#class-String">String</a>, replace_with:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a modified string where all instances of''look_for'' are replaced with ''replace_with''.</td></tr>
<tr>
<td>replacing_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, replace_with:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>replacing_pattern( search_pattern:<a href="Core-Library-API#class-String">String</a>, replacement_pattern:<a href="Core-Library-API#class-String">String</a>, [parens="()":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Search pattern has same "$*?" wildcard format as .extract_strings():<br>&nbsp;&nbsp;- '$' acts as '*' but also denotes a piece to be extracted.<br>Replacement pattern contains '$' to denote implicitly-paired points of substitution'$(0)' etc. to indicate the 0th, etc. extracted value. '$()' can be used toescape the special meaning of a successive '(0)' and '$($)' can be written toindicate a literal '$'.<br><br>If this string contains line breaks then the search is performed on separate linesin order to avoid excessive search times by wildcards.<br><br>Examples:<br>&nbsp;&nbsp;"Alice and Bob".replacing_pattern( "$ and $", "$ &amp; $" ) -&gt; "Alice &amp; Bob"<br>&nbsp;&nbsp;"Alice and Bob".replacing_pattern( "$ and $", "$(1) and $(0)" ) -&gt; "Bob and Alice"<br></td></tr>
<tr>
<td>reserve( additional_bytes:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>rightmost( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>rightmost_common_substring_count( other:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>set_cursor( character_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Sets this string's cursor_offset (in bytes) and cursor_index (in characters)</td></tr>
<tr>
<td>set_indent( indent:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>split( group_size:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Splits this string into groups of size 'group_size'. Specify a negativeto begin grouping on the left or positive to begin grouping on the right.<br><br>Examples:<br>&nbsp;&nbsp;"ABCDEFGH".split(-3) -&gt; ["ABC","DEF","GH"]<br>&nbsp;&nbsp;"ABCDEFGH".split(3)  -&gt; ["AB","CDE","FGH"]<br>&nbsp;&nbsp;println 2000-&gt;String(&amp;binary).split(4).join(' ')<br>&nbsp;&nbsp;&nbsp;&nbsp;# 0000 0000 0000 0000 0000 0111 1101 0000<br></td></tr>
<tr>
<td>split( separator:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>split( separator:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>substring( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>substring( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>substring( span:<a href="Core-Library-API#class-Span-compound">Span</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>( [base=10:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int64>>( [base=10:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to_escaped_ascii( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unescaped( result:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Replaces Rogue escape sequences with the characters they represent.<br><br>\ch       -&gt; ch\b        -&gt; BACKSPACE (Character 8)\e        -&gt; ESCAPE    (Character 27)\f        -&gt; FORM FEED (Character 12)\n        -&gt; NEWLINE   (Character 10)\r        -&gt; RETURN    (Character 13)\t        -&gt; TAB       (Character 9)\v        -&gt; V-TAB     (Character 11)\0        -&gt; NULL      (Character 0)\xHH      -&gt; Character(0xHH)\uHHHH    -&gt; Character(0xHHHH)\[HHHHHH] -&gt; Character(0xHHHHHH)  (H can be 1-6 hex digits)</td></tr>
<tr>
<td>unleft( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
"abc".unleft(1) -&gt; bc</td></tr>
<tr>
<td>unright( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
"abc".unright(1) -&gt; ab</td></tr>
<tr>
<td>up_to_first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>up_to_first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>up_to_last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>up_to_last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>with_prefix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that begins with the given character. If this string already begins with thegiven character then this string is returned unchanged.</td></tr>
<tr>
<td>with_prefix( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that begins with the given text. If this string already begins with the giventext then this string is returned unchanged.</td></tr>
<tr>
<td>with_suffix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that ends with the given character. If this string already ends with thegiven character then this string is returned unchanged.</td></tr>
<tr>
<td>with_suffix( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that ends with the given text. If this string already ends with the giventext then this string is returned unchanged.</td></tr>
<tr>
<td>without_suffix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Like before_suffix() but removes multiple copies of the given character.</td></tr>
<tr>
<td>without_suffix( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Like before_suffix() but removes multiple copies of the given string.</td></tr>
<tr>
<td>word_wrap( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, allow_break_after:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Returns a word-wrapped version of this string as a list of lines.Existing newlines characters will cause a new line to beginimmediately.  Spaces immediately following existing newlinecharacters are preserved.</td></tr>
<tr>
<td>word_wrapped( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, allow_break_after:<a href="Core-Library-API#class-String">String</a>, [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Prints a word-wrapped version of this string to the givenString.  Existing newlines characters will cause a new line tobegin immediately.  Spaces immediately following existing newlinecharacters are preserved.</td></tr>
<tr>
<td>_round_off()</td><td></td><td>
Internal use.<br><br>Removes the last digit and rounds off preceding digits accordingly.<br><br>Requires: this mutable String contains a real number (and only a real number)in the form [0-9]*.[0-9]+</td></tr>
<tr>
<td>_extract_strings( i0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, remaining_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, format:<a href="Core-Library-API#class-String">String</a>, f0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, fcount:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, results:<a href="Collection-Library-API#class-String">String[]</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>_pattern_match_count( i0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, remaining_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, format:<a href="Core-Library-API#class-String">String</a>, f0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, fcount:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-StringIterator-OBcompoundCB"><h3>class StringIterator [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-StringIterator-compound">StringIterator</a></td><td></td></tr>
<tr>
<td>create( string:<a href="Core-Library-API#class-String">String</a>, position:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-StringIterator-compound">StringIterator</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="#class-OptionalDataType-compound">Character?</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;StringIterator&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-StringIterator-compound">StringIterator</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-StringReader"><h3>class StringReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( string:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Core-Library-API#class-StringReader">StringReader</a></td><td></td></tr>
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
<td>has_another( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="#class-ListDataType">Character[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## StringEncoding.rogue
<a name="enum-StringEncoding"><h3>enum StringEncoding</h3></a>


#### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>UTF8</td><td>0</td><td></td></tr>
<tr>
<td>ASCII</td><td>1</td><td></td></tr>
<tr>
<td>ASCII_256</td><td>2</td><td></td></tr>
<tr>
<td>AUTODETECT</td><td>3</td><td></td></tr>
</table>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">StringEncoding[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#enum-StringEncoding">StringEncoding</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#enum-StringEncoding">StringEncoding</a></td><td></td></tr>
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
<td>operator==( other:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## StringPool.rogue
<a name="class-StringPool-OBsingletonCB"><h3>class StringPool [singleton]</h3></a>

extends <a href="#class-ObjectPoolDataType-singleton">ObjectPool&lt;&lt;String&gt;&gt;</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>available</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


## System.rogue
<a name="class-System"><h3>class System</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>command_line_arguments</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>executable_filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>execution_start_ms</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Minus 1 so that initial time is not 0</td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>executable_filepath()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>execution_time()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Execution time in seconds.</td></tr>
<tr>
<td>execution_time_ms()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Execution time in milliseconds.</td></tr>
<tr>
<td>home_folder()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>is_android()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_cygwin()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ios()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_linux()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_macos()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_mobile()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_web()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_windows()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>os()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns one of:<br>&nbsp;&nbsp;macOS<br>&nbsp;&nbsp;Windows<br>&nbsp;&nbsp;iOS<br>&nbsp;&nbsp;Android<br>&nbsp;&nbsp;Cygwin<br>&nbsp;&nbsp;Web<br>&nbsp;&nbsp;Linux (includes Unix and Posix)<br></td></tr>
<tr>
<td>request_gc()</td><td></td><td></td></tr>
<tr>
<td>sync_storage()</td><td></td><td></td></tr>
<tr>
<td>ticks()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Execution time in 1/60th second ticks, +1 to avoid potential logic bugs with 0.</td></tr>
<tr>
<td>time()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>time_ms()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>exit( [result_code=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>find_executable( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="#class-OptionalDataType-compound">File?</a></td><td>
Returns the executable filepath of the given program or else null.Uses 'where' on Windows and 'which' on other platforms.</td></tr>
<tr>
<td>run( command:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sleep( seconds:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td>
Suspends execution of this program for the specified number of seconds.</td></tr>
<tr>
<td>sleep_ms( ms:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>_add_command_line_argument( arg:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-SystemEnvironment-OBsingletonCB"><h3>class SystemEnvironment [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>definitions</td><td><a href="#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
<tr>
<td>names</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>definitions()</td><td><a href="#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
<tr>
<td>names()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>contains( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>set( name:<a href="Core-Library-API#class-String">String</a>, value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## Value.rogue
<a name="class-Value-OBcompoundCB"><h3>class Value [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create_list()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td>
Convenience syntax: @[] is equivalent to Value.create_list()</td></tr>
<tr>
<td>create_table()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td>
Convenience syntax: @{} is equivalent to Value.create_table()</td></tr>
<tr>
<td>create( value:<a href="#class-TableKeyTypeValueType">[String:Value]</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="#class-ListDataType">Value[]</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>box</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>byte</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>character</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>int32</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>int64</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>intxy</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>logical</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>object</td><td><a href="Core-Library-API#class-Object">Object</a></td><td>
Can't be mixed into the union due to GC constraints</td></tr>
<tr>
<td>real</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>real32</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>real64</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>type</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>xy</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xyz</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>as_list()</td><td><a href="#class-ListDataType">Value[]</a></td><td>
If this value .is_list, returns the backing Value[] list; otherwise returns null.</td></tr>
<tr>
<td>as_string()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
If this value .is_string, returns the backing String; otherwise returns null.<br><br>&nbsp;&nbsp;Value     | -&gt;String  |  .as_string<br>&nbsp;&nbsp;----------|-----------|------------<br>&nbsp;&nbsp;null      | "null"    | null<br>&nbsp;&nbsp;undefined | ""        | null<br>&nbsp;&nbsp;"ABC"     | "ABC"     | ABC<br>&nbsp;&nbsp;[3,4]     | "[3,4]"   | null<br>&nbsp;&nbsp;{x:22}    | "{x:22}"  | null<br></td></tr>
<tr>
<td>as_table()</td><td><a href="#class-TableKeyTypeValueType">[String:Value]</a></td><td>
If this value .is_table, returns the backing [String:Value] table; otherwise returns null.</td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>compressed()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>decompressed()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>entries()</td><td><a href="#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;String,Value&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>is_box()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_byte()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_character()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_collection()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_int32()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_int64()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_integer()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_intxy()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_list()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_logical()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_null()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_number()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_object()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_real32()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_real64()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_string()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_table()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_undefined()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_xy()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_xyz()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keys()</td><td><a href="#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;String,Value&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>remove_first()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>remove_last()</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>to<<$Type>>()</td><td>$Type</td><td></td></tr>
<tr>
<td>to<<Geometry::Box>>()</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Byte>>()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Character>>()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int64>>()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to<<Geometry::IntXY>>()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Logical>>()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Real32>>()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Real64>>()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Geometry::XY>>()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>to<<Geometry::XYZ>>()</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>to_list<<$DataType>>()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to_optional<<$Type>>()</td><td><a href="#class-OptionalDataType-compound">$Type?</a></td><td></td></tr>
<tr>
<td>values()</td><td><a href="#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;String,Value&gt;&gt;</a></td><td></td></tr>
<tr>
<td>add( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>add_all( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>contains( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>decode_indexed( id_table:<a href="Codec-Library-API#class-ValueIDLookupTable">ValueIDLookupTable</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>encode_indexed( id_table_builder:<a href="Codec-Library-API#class-ValueIDTableBuilder">ValueIDTableBuilder</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>ensure_list( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>ensure_table( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>first( query:Function(Value)-&gt;Logical )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>get( key:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>insert( value:<a href="Core-Library-API#class-Value-compound">Value</a>, [before_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>last( query:Function(Value)-&gt;Logical )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>locate( value:<a href="Core-Library-API#class-Value-compound">Value</a>, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_last( value:<a href="Core-Library-API#class-Value-compound">Value</a>, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator&( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator*( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator:<<:( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator:>>:( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator:>>>:( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator<>( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator^( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator|( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>operator~( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>remove( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>remove_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>set( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>set( key:<a href="Core-Library-API#class-String">String</a>, value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>set( key:<a href="Core-Library-API#class-Value-compound">Value</a>, value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>sort( compare_fn:Function(Value,Value)-&gt;Logical )</td><td></td><td>
'compare_fn' should return true if the first parameter should be positioned before the second parameter.The values passed will be keys for a Value Table or elements for a Value List.</td></tr>
<tr>
<td>to_compatible_values( other:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td>(Value,Value)</td><td></td></tr>
<tr>
<td>to_json( &formatted, &omit_commas )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>write_json( builder:<a href="Core-Library-API#class-String">String</a>, &formatted, &omit_commas )</td><td></td><td></td></tr>
<tr>
<td>write_json_character( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>write_json_string( st:<a href="Core-Library-API#class-String">String</a>, builder:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## Windows.rogue
<a name="class-Windows-OBsingletonCB"><h3>class Windows [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>is_windows_10_or_greater()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## WorkList.rogue
<a name="class-WorkListOAOA$DataType-$CategoryCACA-OBsingletonCB"><h3>class WorkList<<$DataType,$Category>> [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Multiple worklists can be used concurrently as long as they specify a different$Category as a template parameter. Example:<br><br>&nbsp;&nbsp;uses WorkList<br><br>&nbsp;&nbsp;use numbers = WorkList&lt;&lt;Int32&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;numbers.add( forEach in 1..10 )<br><br>&nbsp;&nbsp;&nbsp;&nbsp;use evens = WorkList&lt;&lt;Int32,Filtered&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;forEach (n in numbers)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (n % 2 == 0) evens.add( n )<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endForEach<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;@trace evens<br>&nbsp;&nbsp;&nbsp;&nbsp;endUse<br><br>&nbsp;&nbsp;endUse<br><br>A WorkList without an explicit category uses category 'Default'.
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>frame</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
current "frame"</td></tr>
<tr>
<td>sp_stack</td><td><a href="#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>stack</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
stack of previous content "frames"</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on_use()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>on_end_use( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
</table>


<a name="class-WorkListOAOA$DataTypeCACA-OBsingletonCB"><h3>class WorkList<<$DataType>> [singleton]</h3></a>

extends <a href="#class-WorkListDataTypeCategory-singleton">WorkList&lt;&lt;$DataType,Default&gt;&gt;</a>


WorkList&lt;&lt;T&gt;&gt; provides an efficient alternative to allocating local listsof type T in frequent and/or recursive calls.<br><br>Internally WorkList uses only two lists: a current work list or "frame"and a "stack" list that saves content across recursive calls. The listsgrow as new "high-level watermark" capacity is required but they arenever freed.<br><br>Each time a WorkList&lt;&lt;T&gt;&gt; is 'use'd it saves any old work list contents,clears the list, and returns it as a new work list. On 'endUse' the currentwork list is cleared again and refilled with its previous contents.<br><br>EXAMPLE<br>&nbsp;&nbsp;method recurse_in_random_directions<br>&nbsp;&nbsp;&nbsp;&nbsp;use dirs = WorkList&lt;&lt;Direction&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dirs.add( Direction.UP, Direction.LEFT, Direction.DOWN, Direction.RIGHT )<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dirs.shuffle<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;forEach (dir in dirs) ...<br>&nbsp;&nbsp;&nbsp;&nbsp;endUse<br>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>frame</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
current "frame"</td></tr>
<tr>
<td>sp_stack</td><td><a href="#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>stack</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
stack of previous content "frames"</td></tr>
</table>


