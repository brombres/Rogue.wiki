<a name="Collection"><h1>Collection</h1></a>

## List.rogue
<a name="class-ByteOBCB"><h3>class Byte[]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">class ListType [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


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
<td>init( hex:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>has_byte_order_mark()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_valid_utf8()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to_base64()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>add( hex:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( hex:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, &uppercase, &lowercase )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string of hexadecimal digit pairs encoding each byte.Uppercase by default unless &amp;lowercase is specified.<br><br>Example:<br><br>&nbsp;&nbsp;println Byte[][0,127,160,255]-&gt;String(&amp;hex) # "007FA0FF"<br></td></tr>
</table>


<a name="class-ListOAOA$DataTypeCACA"><h3>class List<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">class ListType [aspect]</a>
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
<td>element_type</td><td>$DataType</td><td>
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
<td>init( capacity:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>first()</td><td>$DataType</td><td></td></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>is_empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last()</td><td>$DataType</td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>on_return_to_pool()</td><td></td><td></td></tr>
<tr>
<td>permutation_count()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
The permutation count is the factorial of the list size</td></tr>
<tr>
<td>reader()</td><td><a href="Collection-Library-API#class-ListReaderDataType">ListReader&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remove_first()</td><td>$DataType</td><td></td></tr>
<tr>
<td>remove_last()</td><td>$DataType</td><td></td></tr>
<tr>
<td>reverse()</td><td></td><td></td></tr>
<tr>
<td>rewriter()</td><td><a href="Collection-Library-API#class-ListRewriterDataType-compound">ListRewriter&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>rewriter_object()</td><td><a href="Collection-Library-API#class-ListRewriterObjectDataType">ListRewriterObject&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>writer()</td><td><a href="Collection-Library-API#class-ListWriterDataType">ListWriter&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>add( other:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>add( value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>apply( fn:Function($DataType) )</td><td></td><td></td></tr>
<tr>
<td>applying( fn:Function($DataType) )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>cloned( [minimum_capacity=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>contains( other:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( value:$DataType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>copy( dest:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [dest_i1=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>copy( src_i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, src_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, dest_i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>count( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>dim( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>discard( discard_if:Function($DataType)-&gt;Logical )</td><td></td><td>
Discards any item that passes the query function.</td></tr>
<tr>
<td>discard( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [n=1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>discard_from( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>discarding( discard_if:Function($DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
Returns a copy of the list without any item that passes the query function.</td></tr>
<tr>
<td>ensure_capacity( desired_capacity:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>expand( additional_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Adds 'additional_count' items to this list, each with the defaultvalue of null/0/false.</td></tr>
<tr>
<td>expand_to_count( minimum_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Expands the list if necessary to have at least 'minimum_count' elements.</td></tr>
<tr>
<td>expand_to_include( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Expands the list if necessary to include the specified index.</td></tr>
<tr>
<td>fill( value:$DataType, [i1=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td></td><td></td></tr>
<tr>
<td>filter( keep_if:Function($DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>filtered( keep_if:Function($DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>find( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>from( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>from( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$DataType</td><td></td></tr>
<tr>
<td>get( query:Function($DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>insert( other:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [before_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>insert( value:$DataType, [before_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>join( [separator="\n":<a href="Core-Library-API#class-String">String</a>], [output=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>join( [separator='\n':<a href="Core-Library-API#class-Character-primitive">Character</a>], [output=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>keep( keep_if:Function($DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>keeping( keep_if:Function($DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>locate( other:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate( query:Function($DataType)-&gt;Logical, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate( value:$DataType, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_last( other:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_last( query:Function($DataType)-&gt;Logical, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>locate_last( value:$DataType, i1:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>map<<$ToType>>( map_fn:Function($DataType)-&gt;$ToType )</td><td><a href="#class-ListDataType">$ToType[]</a></td><td></td></tr>
<tr>
<td>modified( fn:Function($DataType)-&gt;$DataType )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>modify( fn:Function($DataType)-&gt;$DataType )</td><td></td><td></td></tr>
<tr>
<td>operator*( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
Creates a new list containing 'n' concatenated copies of this list.Useful for creating an array-style list. For example, a list of 256 0's: [0] * 256</td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>permutation( n:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, output_list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
n           - A value between 0 and (permutation_count-1).  0 gives the<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;original list and (permutation_count-1) gives the list in<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;reverse order.<br>output_list - A optional existing list to store the output permutation in.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Will be created dynamically if not passed in.<br></td></tr>
<tr>
<td>random( [generator=Random:<a href="Math-Library-API#class-Random-singleton">Random</a>] )</td><td>$DataType</td><td>
Returns an element at random</td></tr>
<tr>
<td>reduce<<$ToType>>( reduce_fn:Function(Int32,$DataType,$ToType)-&gt;$ToType )</td><td>$ToType</td><td></td></tr>
<tr>
<td>remove( query:Function($DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
Returns the list of items that pass the query function while removingthem from this list.</td></tr>
<tr>
<td>remove( value:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>remove_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$DataType</td><td></td></tr>
<tr>
<td>remove_first( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td>
Removes and returns the first item that satisfies the query function.</td></tr>
<tr>
<td>remove_last( query:Function($DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td>
Removes and returns the first item that satisfies the query function.</td></tr>
<tr>
<td>remove_random( [generator=Random:<a href="Math-Library-API#class-Random-singleton">Random</a>] )</td><td>$DataType</td><td>
Removes and returns an element at randomIf list is empty, returns the default value for the type (0/false/null).</td></tr>
<tr>
<td>reserve( additional_capacity:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>reverse( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>rotate_left( w:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, h:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Treats this list as a 2D WxH set of data and rotates it 90º counter-clockwise.The data must then be accessed using HxW.</td></tr>
<tr>
<td>rotate_right( w:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, h:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Treats this list as a 2D WxH set of data and rotates it 90º clockwise.The data must then be accessed using HxW.</td></tr>
<tr>
<td>set( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>set_first( new_value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>set_last( new_value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>shift( delta:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>shuffle( [generator=Random:<a href="Math-Library-API#class-Random-singleton">Random</a>] )</td><td></td><td></td></tr>
<tr>
<td>shuffled( [generator=Random:<a href="Math-Library-API#class-Random-singleton">Random</a>] )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort( compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>sorted( compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>subset( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>subset( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>swap( i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>zero( [i1=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], count:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ListIteratorOAOA$DataTypeCACA-OBcompoundCB"><h3>class ListIterator<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [position=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [limit=-1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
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
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ListIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-ListIteratorDataType-compound">ListIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td>$DataType</td><td></td></tr>
<tr>
<td>to<<$DataType[]>>( result:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to_list( result:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


<a name="class-ListReaderOAOA$DataTypeCACA"><h3>class ListReader<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_limited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>limit</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [position=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, position:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Collection-Library-API#class-ListReaderDataType">ListReader&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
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


<a name="class-ListType-OBaspectCB"><h3>class ListType [aspect]</h3></a>


<a name="class-ListWriterOAOA$DataTypeCACA"><h3>class ListWriter<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Collection-Library-API#class-ListWriterDataType">ListWriter&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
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


<a name="class-PropertyInfoOBCB"><h3>class PropertyInfo[]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">class ListType [aspect]</a>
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
<td>element_type</td><td><a href="Introspection-Library-API#class-PropertyInfo-compound">PropertyInfo</a></td><td>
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
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
</table>


<a name="class-StringOBCB"><h3>class String[]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">class ListType [aspect]</a>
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
<td>element_type</td><td><a href="Core-Library-API#class-String">String</a></td><td>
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
<td>conjoin( [conjunction="and":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
["alpha","beta","gamma"].conjoin -&gt; "alpha, beta, and gamma"</td></tr>
<tr>
<td>join( [separator="\n":<a href="Core-Library-API#class-String">String</a>], [output=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
A better version of join() for String lists</td></tr>
</table>


<a name="class-XMLOBCB"><h3>class XML[]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>, <a href="Collection-Library-API#class-ListType-OBaspectCB">class ListType [aspect]</a>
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
<td>element_type</td><td><a href="Codec-Library-API#class-XML">XML</a></td><td>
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
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>( &formatted )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>write( builder:<a href="Core-Library-API#class-String">String</a>, &formatted )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


## ListLookupTable.rogue
<a name="class-ListLookupTableOAOA$KeyType-$ValueTypeCACA"><h3>class ListLookupTable<<$KeyType,$ValueType>></h3></a>

extends <a href="#class-TableKeyTypeValueType">[$KeyType:$ValueType[]]</a>


A table with $KeyType keys and lists of $ValueType as values.
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="#class-ListDataType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType[]&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct positionas entries are added or redefined.</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>add( key:$KeyType, value:$ValueType )</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>add( other:<a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>contains( key:$KeyType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>remove( key:$KeyType, value:$ValueType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>set( key:$KeyType, value:$ValueType )</td><td><a href="Collection-Library-API#class-ListLookupTableKeyTypeValueType">ListLookupTable&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


## ListRewriter.rogue
<a name="class-ListRewriterOAOA$DataTypeCACA-OBcompoundCB"><h3>class ListRewriter<<$DataType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [read_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [write_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Collection-Library-API#class-ListRewriterDataType-compound">ListRewriter&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>write_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ListRewriter&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-ListRewriterDataType-compound">ListRewriter&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td>$DataType</td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


<a name="class-ListRewriterObjectOAOA$DataTypeCACA"><h3>class ListRewriterObject<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>list</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>write_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, [read_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [write_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>finish()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read()</td><td>$DataType</td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>peek( [lookahead=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td>$DataType</td><td></td></tr>
<tr>
<td>write( value:$DataType )</td><td></td><td></td></tr>
</table>


## Node.rogue
<a name="class-NodeOAOA$ExtendedNodeTypeCACA"><h3>class Node<<$ExtendedNodeType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>children()</td><td><a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>clear_structure_modified()</td><td></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_sibling()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>node_name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remove_children()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove_first()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove_last()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>split()</td><td>(head:$ExtendedNodeType,tail:$ExtendedNodeType)</td><td>
Returns (head,tail)</td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>add( new_child:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>add_next( new_sibling:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>apply( fn:Function($ExtendedNodeType) )</td><td></td><td>
Recursively traverse this node and all its children, calling fn(node) on each.</td></tr>
<tr>
<td>contains( node:$ExtendedNodeType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>detach( &preserve_next )</td><td>$ExtendedNodeType</td><td>
Detaches this node from its current parent and all of its siblings.<br><br>preserve_next<br>&nbsp;&nbsp;When true, this node's 'next' is not cleared. Nodes that are the head<br>&nbsp;&nbsp;sibling of a list can be added as children; this flag is used internally<br>&nbsp;&nbsp;to making sure a node is detached while not accidentally removing all<br>&nbsp;&nbsp;successive nodes.<br></td></tr>
<tr>
<td>discard( fn:Function($ExtendedNodeType)-&gt;Logical )</td><td>$ExtendedNodeType</td><td>
Discards (detaches) any node in this tree that match the query.fn(node) should return true to discard that node, false to keep it.Returns the original root or null if the root has been discarded.</td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>insert( new_child:$ExtendedNodeType, [before_index=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>insert_next( new_sibling:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>locate( child:$ExtendedNodeType )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td>
Returns 0-based index of child in this node's children or else null.</td></tr>
<tr>
<td>remove( child:$ExtendedNodeType )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>remove_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>set( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set_first( node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set_last( node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set_next( node:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set_parent( new_parent:$ExtendedNodeType )</td><td></td><td></td></tr>
<tr>
<td>set_structure_modified( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
</table>


<a name="class-NodeIteratorOAOA$ExtendedNodeTypeCACA-OBcompoundCB"><h3>class NodeIterator<<$ExtendedNodeType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$ExtendedNodeType )</td><td><a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$ExtendedNodeType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read()</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="#class-OptionalDataType-compound">$ExtendedNodeType?</a></td><td></td></tr>
<tr>
<td>to<<$ExtendedNodeType[]>>()</td><td><a href="#class-ListDataType">$ExtendedNodeType[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="#class-ListDataType">$ExtendedNodeType[]</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-NodeIteratorExtendedNodeType-compound">NodeIterator&lt;&lt;$ExtendedNodeType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-NodeVisitorOAOA$ExtendedNodeTypeCACA"><h3>class NodeVisitor<<$ExtendedNodeType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on( node:$ExtendedNodeType )</td><td>$ExtendedNodeType</td><td>
Default handler - overload for specialized `node` types if desired.</td></tr>
<tr>
<td>on_visit( node:$ExtendedNodeType )</td><td></td><td>
Overload this method to handle extended node types</td></tr>
<tr>
<td>visit( node:$ExtendedNodeType )</td><td>$ExtendedNodeType</td><td></td></tr>
<tr>
<td>visit_children( node:$ExtendedNodeType )</td><td></td><td>
Overload this method to handle extended node types if desired</td></tr>
</table>


## Quicksort.rogue
<a name="class-QuicksortOAOA$DataTypeCACA"><h3>class Quicksort<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical, i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## Set.rogue
<a name="class-SetOAOA$DataTypeCACA"><h3>class Set<<$DataType>></h3></a>

extends <a href="#class-TableKeyTypeValueType">[$DataType:$DataType]</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="#class-ListDataType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;,TableEntry&lt;&lt;$DataType,$DataType&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct positionas entries are added or redefined.</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>add( value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>difference( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>intersection( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>operator&( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator|( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>print_to( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>union( other:<a href="Collection-Library-API#class-SetDataType">Set&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
</table>


## ShakerSort.rogue
<a name="class-ShakerSortOAOA$DataTypeCACA"><h3>class ShakerSort<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Peforms a Cocktail Shaker Sort AKA bidirectional Bubble Sort. Useful to avoid doing extrawork when a list is nearly sorted and just needs a touch-up.
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>single_forward_pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>single_forward_pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns 'true' if any changes occur.</td></tr>
<tr>
<td>single_reverse_pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>single_reverse_pass( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns 'true' if any changes occur.</td></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


## Spreadsheet.rogue
<a name="class-Cell"><h3>class Cell</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>column</td><td><a href="Collection-Library-API#class-Column">Column</a></td><td></td></tr>
<tr>
<td>format</td><td><a href="Collection-Library-API#class-Format">Format</a></td><td></td></tr>
<tr>
<td>row</td><td><a href="Collection-Library-API#class-Row">Row</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( column:<a href="Collection-Library-API#class-Column">Column</a>, row:<a href="Collection-Library-API#class-Row">Row</a>, [value=undefined:<a href="Core-Library-API#class-Value-compound">Value</a>] )</td><td></td><td></td></tr>
<tr>
<td>delete_column()</td><td></td><td></td></tr>
<tr>
<td>delete_row()</td><td></td><td></td></tr>
<tr>
<td>is_empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int64>>()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Logical>>()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Real64>>()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>print( builder:<a href="Core-Library-API#class-String">String</a>, [width=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], &csv )</td><td></td><td></td></tr>
<tr>
<td>set_value( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Column"><h3>class Column</h3></a>

extends <a href="Collection-Library-API#class-Header">Header</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cells</td><td><a href="#class-ListDataType">Cell[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>delete()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>set( row_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
</table>


<a name="class-CSVParser"><h3>class CSVParser</h3></a>

extends <a href="Collection-Library-API#class-CSVScanner">CSVScanner</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>column</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>row</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>row_builder</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, csv:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, scanner:<a href="IO-Library-API#class-Scanner">Scanner</a> )</td><td></td><td></td></tr>
<tr>
<td>on_row()</td><td></td><td></td></tr>
<tr>
<td>on_cell( content:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-CSVScanner"><h3>class CSVScanner</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>builder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>column</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>row</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>scanner</td><td><a href="IO-Library-API#class-Scanner">Scanner</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( csv:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( scanner:<a href="IO-Library-API#class-Scanner">Scanner</a> )</td><td></td><td></td></tr>
<tr>
<td>consume_eol()</td><td></td><td></td></tr>
<tr>
<td>next_is_end_of_cell()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_is_eol()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_row()</td><td></td><td></td></tr>
<tr>
<td>on_table()</td><td></td><td></td></tr>
<tr>
<td>read_quoted_content()</td><td></td><td></td></tr>
<tr>
<td>read_regular_content()</td><td></td><td></td></tr>
<tr>
<td>scan_cell()</td><td></td><td></td></tr>
<tr>
<td>scan_row()</td><td></td><td></td></tr>
<tr>
<td>scan_table()</td><td></td><td></td></tr>
<tr>
<td>on_cell( content:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Format"><h3>class Format</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>GENERAL</td><td><a href="Collection-Library-API#class-GeneralFormat">GeneralFormat</a></td><td></td></tr>
<tr>
<td>MONEY</td><td><a href="Collection-Library-API#class-MoneyFormat">MoneyFormat</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Collection-Library-API#class-Format">Format</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>parse( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Value-compound">Value</a>, builder:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-GeneralFormat"><h3>class GeneralFormat</h3></a>

extends <a href="Collection-Library-API#class-Format">Format</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Value-compound">Value</a>, builder:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Header"><h3>class Header</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cells</td><td><a href="#class-ListDataType">Cell[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( table:<a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a>, index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>add( cell:<a href="Collection-Library-API#class-Cell">Cell</a> )</td><td></td><td></td></tr>
<tr>
<td>find( query:Function(Cell)-&gt;Logical )</td><td><a href="#class-OptionalDataType-compound">Cell?</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-Cell">Cell</a></td><td></td></tr>
<tr>
<td>get( query:Function(Cell)-&gt;Logical )</td><td><a href="#class-ListDataType">Cell[]</a></td><td></td></tr>
</table>


<a name="class-MoneyFormat"><h3>class MoneyFormat</h3></a>

extends <a href="Collection-Library-API#class-Format">Format</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>parse( value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Value-compound">Value</a>, builder:<a href="Core-Library-API#class-String">String</a>, width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Row"><h3>class Row</h3></a>

extends <a href="Collection-Library-API#class-Header">Header</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cells</td><td><a href="#class-ListDataType">Cell[]</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>table</td><td><a href="Collection-Library-API#class-Spreadsheet">Spreadsheet</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>delete()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>set( column_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Spreadsheet"><h3>class Spreadsheet</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>columns</td><td><a href="#class-ListDataType">Column[]</a></td><td></td></tr>
<tr>
<td>rows</td><td><a href="#class-ListDataType">Row[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( csv:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( csv_file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>add_column()</td><td><a href="Collection-Library-API#class-Column">Column</a></td><td></td></tr>
<tr>
<td>add_row()</td><td><a href="Collection-Library-API#class-Row">Row</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_csv()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>add_column( values:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Collection-Library-API#class-Column">Column</a></td><td></td></tr>
<tr>
<td>add_row( values:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td><a href="Collection-Library-API#class-Row">Row</a></td><td></td></tr>
<tr>
<td>delete_column( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>delete_row( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>get( column:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, row:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Value-compound">Value</a></td><td></td></tr>
<tr>
<td>save( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>set( column:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, row:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, value:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>_reindex()</td><td></td><td></td></tr>
</table>


## Table.rogue
<a name="class-TableOAOA$KeyType-$ValueTypeCACA"><h3>class Table<<$KeyType,$ValueType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Collection-Library-API#class-TableType-OBaspectCB">class TableType [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bin_mask</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bins</td><td><a href="#class-ListDataType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_entry_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>sort_function</td><td>Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical</td><td>
Optional function which, if defined, is used to place each entry into the correct positionas entries are added or redefined.</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( bin_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( other:<a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>entries()</td><td><a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound.</td></tr>
<tr>
<td>first()</td><td>$ValueType</td><td></td></tr>
<tr>
<td>is_empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keys()</td><td><a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound.</td></tr>
<tr>
<td>random()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_list()</td><td><a href="#class-ListDataType">$ValueType[]</a></td><td></td></tr>
<tr>
<td>values()</td><td><a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
Returns an iterator compound.</td></tr>
<tr>
<td>add( other:<a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>contains( key:$KeyType )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( query:Function($ValueType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>discard( query:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>entry_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>find( key:$KeyType )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>first( query:Function($ValueType)-&gt;Logical )</td><td><a href="#class-OptionalDataType-compound">$ValueType?</a></td><td></td></tr>
<tr>
<td>get( key:$KeyType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>get( key:$KeyType, default_value:$ValueType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>get( query:Function($ValueType)-&gt;Logical )</td><td><a href="#class-ListDataType">$ValueType[]</a></td><td></td></tr>
<tr>
<td>locate( query:Function($ValueType)-&gt;Logical )</td><td><a href="#class-ListDataType">$KeyType[]</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print_to( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remove( entry:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remove( key:$KeyType )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>remove( query:Function($ValueType)-&gt;Logical )</td><td><a href="#class-ListDataType">$ValueType[]</a></td><td>
Returns the list of values that pass the query function while removingthem from this table.</td></tr>
<tr>
<td>remove_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>set( key:$KeyType, value:$ValueType )</td><td></td><td></td></tr>
<tr>
<td>set_sort_function( sort_function:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>sort( compare_fn:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>sorted( compare_fn:Function(TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;,TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;)-&gt;Logical )</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">Table&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>_grow()</td><td></td><td>
Grow by a factor of two</td></tr>
<tr>
<td>_adjust_entry_order( entry:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>_place_entry_in_order( entry:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
<tr>
<td>_unlink( entry:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td></td><td></td></tr>
</table>


<a name="class-TableEntriesIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h3>class TableEntriesIterator<<$KeyType,$ValueType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="#class-OptionalDataType-compound">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;?</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::TableEntry<<$KeyType,$ValueType>>[]>>( result:<a href="#class-ListDataType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a> )</td><td><a href="#class-ListDataType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
<tr>
<td>to_list( result:<a href="#class-ListDataType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a> )</td><td><a href="#class-ListDataType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;[]</a></td><td></td></tr>
</table>


<a name="class-TableEntryOAOA$KeyType-$ValueTypeCACA"><h3>class TableEntry<<$KeyType,$ValueType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>adjacent_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
next entry in bin - same hash code after masking</td></tr>
<tr>
<td>hash</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>key</td><td>$KeyType</td><td></td></tr>
<tr>
<td>next_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
next entry in order - could be totally different hash</td></tr>
<tr>
<td>previous_entry</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td>
previous entry in order</td></tr>
<tr>
<td>value</td><td>$ValueType</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( _key:$KeyType, _value:$ValueType, _hash:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>_1()</td><td>$KeyType</td><td></td></tr>
<tr>
<td>_2()</td><td>$ValueType</td><td></td></tr>
</table>


<a name="class-TableKeysIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h3>class TableKeysIterator<<$KeyType,$ValueType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$KeyType</td><td></td></tr>
<tr>
<td>read()</td><td>$KeyType</td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="#class-OptionalDataType-compound">$KeyType?</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$KeyType</td><td></td></tr>
<tr>
<td>to<<$KeyType[]>>( result:<a href="#class-ListDataType">$KeyType[]</a> )</td><td><a href="#class-ListDataType">$KeyType[]</a></td><td></td></tr>
<tr>
<td>to_list( result:<a href="#class-ListDataType">$KeyType[]</a> )</td><td><a href="#class-ListDataType">$KeyType[]</a></td><td></td></tr>
</table>


<a name="class-TableType-OBaspectCB"><h3>class TableType [aspect]</h3></a>


<a name="class-TableValuesIteratorOAOA$KeyType-$ValueTypeCACA-OBcompoundCB"><h3>class TableValuesIterator<<$KeyType,$ValueType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:<a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td><a href="Collection-Library-API#class-TableEntryKeyTypeValueType">TableEntry&lt;&lt;$KeyType,$ValueType&gt;&gt;</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td>$ValueType</td><td></td></tr>
<tr>
<td>read()</td><td>$ValueType</td><td></td></tr>
<tr>
<td>read_another()</td><td><a href="#class-OptionalDataType-compound">$ValueType?</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;$KeyType,$ValueType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek( lookahead:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td>$ValueType</td><td></td></tr>
<tr>
<td>to<<$ValueType[]>>( result:<a href="#class-ListDataType">$ValueType[]</a> )</td><td><a href="#class-ListDataType">$ValueType[]</a></td><td></td></tr>
<tr>
<td>to_list( result:<a href="#class-ListDataType">$ValueType[]</a> )</td><td><a href="#class-ListDataType">$ValueType[]</a></td><td></td></tr>
</table>


## Timsort.rogue
<a name="class-TimsortOAOA$DataTypeCACA"><h3>class Timsort<<$DataType>></h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>gallop_threshold</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>runs</td><td><a href="#class-ListDataType">Span[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_binary_sort( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, low:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, start:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_count_and_order_run( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, low:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_gallop_left( key:$DataType, list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, base:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, len:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, hint:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_gallop_right( key:$DataType, list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, base:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, len:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, hint:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_merge_at( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_merge_collapse( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_merge_force_collapse( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_merge_high( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, base1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, len1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, base2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, len2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_merge_low( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, base1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, len1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, base2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, len2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, compare_fn:Function($DataType,$DataType)-&gt;Logical )</td><td></td><td></td></tr>
<tr>
<td>_min_run_length( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_reverse_range( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a>, low:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## Wiring.rogue
<a name="routine-wiringOAOA$TypeCACAOPCP"><h3>routine wiring<<$Type>>()</h3></a>



<a name="class-WiringManager-OBsingletonCB"><h3>class WiringManager [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>wires</td><td><a href="#class-TableKeyTypeValueType">[String:Object]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>wiring<<$Type>>()</td><td>$Type</td><td></td></tr>
</table>


