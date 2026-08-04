# Boxed.rogue
<a name="class-Boxed"><h2>class Boxed</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>size()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-BoxedOAOA$DataTypeCACA"><h2>class Boxed<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-Boxed">Boxed</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType&gt;&gt;()</td><td>$DataType</td><td></td></tr>
</table>


# Dim.rogue
<a name="routine-DimOAOA$DataTypeCACAOP-n-Int---CP"><h2>routine Dim&lt;&lt;$DataType&gt;&gt;( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</h2></a>



# Exception.rogue
<a name="class-AssertionError"><h2>class AssertionError</h2></a>

extends <a href="Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


<a name="class-Error"><h2>class Error</h2></a>

extends <a href="Core-Library-API#class-Exception">Exception</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


<a name="class-Exception"><h2>class Exception</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>display( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( message:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>display()</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>save&#95;stack&#95;trace()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-IOError"><h2>class IOError</h2></a>

extends <a href="Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


<a name="class-OutOfBoundsError"><h2>class OutOfBoundsError</h2></a>

extends <a href="Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( message:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UnsupportedOperationError"><h2>class UnsupportedOperationError</h2></a>

extends <a href="Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( operation_name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# Global.rogue
<a name="class-Global-OBsingletonCB"><h2>class Global [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call&#95;exit&#95;functions()</td><td></td><td>
Called by the native layer when the program is ending normally or exiting due to a System.exit(Int32) call. Ensure these functions won't be called multiple times </td></tr>
<tr>
<td>on&#95;control&#95;c( signum:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;segmentation&#95;fault( signum:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>exit_functions</td><td>Function())[</td><td></td></tr>
<tr>
<td>global_output_buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>log</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>output</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>abs( n:<a href="Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>configure&#95;standard&#95;output()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;even( n:<a href="Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;odd( n:<a href="Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;exit( fn:Function() )</td><td></td><td></td></tr>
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
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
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
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;indent( new_indent:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


# GlobalID.rogue
<a name="enum-GlobalID"><h2>enum GlobalID</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
CATEGORIES are generated by compiler. 
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>&lt;RangeUpTo&gt;</td><td>1</td><td></td></tr>
<tr>
<td>&lt;RangeUpToLessThan&gt;</td><td>2</td><td></td></tr>
<tr>
<td>&lt;RangeDownTo&gt;</td><td>3</td><td></td></tr>
<tr>
<td>&lt;RangeDownToGreaterThan&gt;</td><td>4</td><td></td></tr>
<tr>
<td>&lt;Default&gt;</td><td>5</td><td></td></tr>
<tr>
<td>&lt;discard_leading_whitespace&gt;</td><td>6</td><td></td></tr>
<tr>
<td>&lt;non_whitespace&gt;</td><td>7</td><td></td></tr>
<tr>
<td>&lt;whitespace_run&gt;</td><td>8</td><td></td></tr>
<tr>
<td>&lt;HOMEDRIVE&gt;</td><td>9</td><td></td></tr>
<tr>
<td>&lt;HOMEPATH&gt;</td><td>10</td><td></td></tr>
<tr>
<td>&lt;HOME&gt;</td><td>11</td><td></td></tr>
<tr>
<td>&lt;SHELL&gt;</td><td>12</td><td></td></tr>
<tr>
<td>&lt;x&gt;</td><td>13</td><td></td></tr>
<tr>
<td>&lt;y&gt;</td><td>14</td><td></td></tr>
<tr>
<td>&lt;position&gt;</td><td>15</td><td></td></tr>
<tr>
<td>&lt;width&gt;</td><td>16</td><td></td></tr>
<tr>
<td>&lt;height&gt;</td><td>17</td><td></td></tr>
<tr>
<td>&lt;w&gt;</td><td>18</td><td></td></tr>
<tr>
<td>&lt;h&gt;</td><td>19</td><td></td></tr>
<tr>
<td>&lt;size&gt;</td><td>20</td><td></td></tr>
<tr>
<td>&lt;list&gt;</td><td>21</td><td></td></tr>
<tr>
<td>&lt;index&gt;</td><td>22</td><td></td></tr>
<tr>
<td>&lt;table&gt;</td><td>23</td><td></td></tr>
<tr>
<td>&lt;key&gt;</td><td>24</td><td></td></tr>
<tr>
<td>&lt;Undefined&gt;</td><td>25</td><td></td></tr>
<tr>
<td>&lt;COLORTERM&gt;</td><td>26</td><td></td></tr>
<tr>
<td>&lt;ENTER&gt;</td><td>27</td><td></td></tr>
<tr>
<td>&lt;LEAVE&gt;</td><td>28</td><td></td></tr>
<tr>
<td>&lt;MOVE&gt;</td><td>29</td><td></td></tr>
<tr>
<td>&lt;PRESS&gt;</td><td>30</td><td></td></tr>
<tr>
<td>&lt;RELEASE&gt;</td><td>31</td><td></td></tr>
<tr>
<td>&lt;DRAG_START&gt;</td><td>32</td><td></td></tr>
<tr>
<td>&lt;DRAG_MOVE&gt;</td><td>33</td><td></td></tr>
<tr>
<td>&lt;DRAG_STOP&gt;</td><td>34</td><td></td></tr>
<tr>
<td>&lt;TextField.on_value_changed&gt;</td><td>35</td><td></td></tr>
<tr>
<td>&lt;TextField.on_commit&gt;</td><td>36</td><td></td></tr>
<tr>
<td>&lt;LEFT&gt;</td><td>37</td><td></td></tr>
<tr>
<td>&lt;local_id_start&gt;</td><td>38</td><td></td></tr>
<tr>
<td>&lt;local_id&gt;</td><td>39</td><td></td></tr>
<tr>
<td>&lt;local_dot&gt;</td><td>40</td><td></td></tr>
<tr>
<td>&lt;plus&gt;</td><td>41</td><td></td></tr>
<tr>
<td>&lt;domain_id_start&gt;</td><td>42</td><td></td></tr>
<tr>
<td>&lt;tag&gt;</td><td>43</td><td></td></tr>
<tr>
<td>&lt;domain_id&gt;</td><td>44</td><td></td></tr>
<tr>
<td>&lt;domain_id_hyphen&gt;</td><td>45</td><td></td></tr>
<tr>
<td>&lt;domain_id_dot&gt;</td><td>46</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-GlobalID">GlobalID[]</a></td><td></td></tr>
<tr>
<td>lookup</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[String:GlobalID]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>find( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">GlobalID?</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>disconnect&#95;signal&#95;group()</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;signals()</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;signal( connection:<a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a> )</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;signals( group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(), &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(), group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(Variant), &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(Variant), group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>signal( [args=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-GlobalIDSegmentParser-OBcompoundCB"><h2>class GlobalIDSegmentParser [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-GlobalIDSegmentParser-compound">GlobalIDSegmentParser</a></td><td></td></tr>
<tr>
<td>create( id:<a href="Core-Library-API#class-String">String</a>, [next_i=1:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-GlobalIDSegmentParser-compound">GlobalIDSegmentParser</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>id</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next_i</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-GlobalIDSegmentParser-compound">GlobalIDSegmentParser</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another( [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;GlobalIDSegmentParser&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Object.rogue
<a name="class-Object"><h2>class Object</h2></a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hash&#95;code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
deprecated in favor of .hashcode() </td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>library&#95;name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>object&#95;id()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>object&#95;refcount()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>poison&#95;object()</td><td></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>release&#95;object()</td><td></td><td>
Increments an internal reference count. When the reference count reaches zero and this object is no longer visible to Rogue, it will be garbage-collected at some future point. This call does not itself trigger a garbage collection. </td></tr>
<tr>
<td>retain&#95;object()</td><td></td><td>
Increments an internal reference count that prevents this object from being garbage-collected when no longer visible to Rogue. </td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;id()</td><td><a href="Core-Library-API#class-TypeID-compound">TypeID</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>type&#95;info&#95;index()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>type&#95;name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>write&#95;json( builder:<a href="Codec-Library-API#class-JSON">JSON</a>, &formatted, &omit_commas, &ending_newline=true )</td><td></td><td></td></tr>
</table>


# Optional.rogue
<a name="class-OptionalOAOA$DataTypeCACA-OBcompoundCB"><h2>class Optional<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-OptionalType-OBaspectCB">OptionalType</a>, <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>create( value:$DataType, [exists=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>create&#95;from( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>exists</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>require&#95;value()</td><td>$DataType</td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;$DataType?&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-OptionalType-OBaspectCB"><h2>class OptionalType [aspect]</h2></a>


# Primitives.rogue
<a name="class-Byte-OBprimitiveCB"><h2>class Byte [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Byte-primitive">Byte</a>, high:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][,]<br><br>&nbsp;&nbsp;C-esque "[attributes][N]" - most attributes must come<br>&nbsp;&nbsp;before optional "N" but can otherwise be in any order.<br>&nbsp;&nbsp;[,|x|b] can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'b' - Format in base 2 (binary).<br>&nbsp;&nbsp;'x' - Format in base 16 (hexadecimal).<br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces.<br>&nbsp;&nbsp;',' - Add commas.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Byte-primitive">Byte</a>, high:<a href="Core-Library-API#class-Byte-primitive">Byte</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>minimum&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( bits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>signed()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( [digits=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Character-OBprimitiveCB"><h2>class Character [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>equals( other:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;alphanumeric()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;base64&#95;digit()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;letter()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;lowercase()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;uppercase()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;identifier( [additional_characters="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;identifier&#95;start( [additional_characters="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;number( [base=10:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>minimum&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( bits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>print&#95;escaped&#95;ascii( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>], [writer=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>print&#95;escaped&#95;unicode( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>], [writer=Global:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;base64&#95;value()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&#95;lowercase()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to&#95;uppercase()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( [digits=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;escaped&#95;ascii( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;escaped&#95;unicode( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;number( [base=10:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-CommonCompoundMethods-OBaspectCB"><h2>class CommonCompoundMethods [aspect]</h2></a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-CommonPrimitiveMethods-OBaspectCB"><h2>class CommonPrimitiveMethods [aspect]</h2></a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB"><h2>class CommonPrimitiveMethods<<$DataType>> [aspect]</h2></a>

augments <a href="Core-Library-API#class-CommonPrimitiveMethodsDataType-aspect">CommonPrimitiveMethods&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td>$DataType</td><td></td></tr>
<tr>
<td>clamped( low:$DataType, high:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>clamped&#95;high( high:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>clamped&#95;low( low:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:$DataType, high:$DataType, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>or&#95;larger( other:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>or&#95;smaller( other:$DataType )</td><td>$DataType</td><td></td></tr>
<tr>
<td>sign()</td><td>$DataType</td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Int-OBprimitiveCB"><h2>class Int [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Int-primitive">Int</a>, high:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][,]<br><br>&nbsp;&nbsp;C-esque "[attributes][N]" - most attributes must come<br>&nbsp;&nbsp;before optional "N" but can otherwise be in any order.<br>&nbsp;&nbsp;[,|x|b] can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'b' - Format in base 2 (binary).<br>&nbsp;&nbsp;'x' - Format in base 16 (hexadecimal).<br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces.<br>&nbsp;&nbsp;',' - Add commas.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Int-primitive">Int</a>, high:<a href="Core-Library-API#class-Int-primitive">Int</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>minimum&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( bits:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>print&#95;power&#95;of&#95;2( base:<a href="Core-Library-API#class-Int-primitive">Int</a>, digits:<a href="Core-Library-API#class-Int-primitive">Int</a>, buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Core-Library-API#class-Int-primitive">Int</a>, &clamp=true )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns the progress of this number along the interval from a to b. Examples: <br>&nbsp;&nbsp;1.progress(1,5) -&gt; 0.00<br>&nbsp;&nbsp;2.progress(1,5) -&gt; 0.25<br>&nbsp;&nbsp;3.progress(1,5) -&gt; 0.50<br>&nbsp;&nbsp;4.progress(1,5) -&gt; 0.75<br>&nbsp;&nbsp;5.progress(1,5) -&gt; 1.00<br>&nbsp;&nbsp;2.progress(5,1) -&gt; 0.75<br></td></tr>
<tr>
<td>real&#95;bits()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>rol( nbits:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>ror( nbits:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>th()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns Nst, Nnd, Nrd, Nth as appropriate Example: <br>&nbsp;&nbsp;local n = 23<br>&nbsp;&nbsp;println n.th  # 23rd<br></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;power&#95;of&#95;2()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( [digits=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;digit( &base64 )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Int---OBprimitiveCB"><h2>class Int32 [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, high:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][,]<br><br>&nbsp;&nbsp;C-esque "[attributes][N]" - most attributes must come<br>&nbsp;&nbsp;before optional "N" but can otherwise be in any order.<br>&nbsp;&nbsp;[,|x|b] can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'b' - Format in base 2 (binary).<br>&nbsp;&nbsp;'x' - Format in base 16 (hexadecimal).<br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces.<br>&nbsp;&nbsp;',' - Add commas.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, high:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>minimum&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( bits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>print&#95;power&#95;of&#95;2( base:<a href="Core-Library-API#class-Int-primitive">Int</a>, digits:<a href="Core-Library-API#class-Int-primitive">Int</a>, buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, b:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, &clamp=true )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns the progress of this number along the interval from a to b. Examples: <br>&nbsp;&nbsp;1.progress(1,5) -&gt; 0.00<br>&nbsp;&nbsp;2.progress(1,5) -&gt; 0.25<br>&nbsp;&nbsp;3.progress(1,5) -&gt; 0.50<br>&nbsp;&nbsp;4.progress(1,5) -&gt; 0.75<br>&nbsp;&nbsp;5.progress(1,5) -&gt; 1.00<br>&nbsp;&nbsp;2.progress(5,1) -&gt; 0.75<br></td></tr>
<tr>
<td>real&#95;bits()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>rol( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>ror( nbits:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>th()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns Nst, Nnd, Nrd, Nth as appropriate Example: <br>&nbsp;&nbsp;local n = 23<br>&nbsp;&nbsp;println n.th  # 23rd<br></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;power&#95;of&#95;2()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int64&gt;&gt;( unsigned:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( [digits=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;digit( &base64 )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Int---OBprimitiveCB"><h2>class Int64 [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, high:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a>, [bits=64:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][,]<br><br>&nbsp;&nbsp;C-esque "[attributes][N]" - most attributes must come<br>&nbsp;&nbsp;before optional "N" but can otherwise be in any order.<br>&nbsp;&nbsp;[,|x|b] can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'b' - Format in base 2 (binary).<br>&nbsp;&nbsp;'x' - Format in base 16 (hexadecimal).<br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces.<br>&nbsp;&nbsp;',' - Add commas.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, high:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>minimum&#95;bits()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( bits:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>print&#95;power&#95;of&#95;2( base:<a href="Core-Library-API#class-Int-primitive">Int</a>, digits:<a href="Core-Library-API#class-Int-primitive">Int</a>, buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, b:<a href="Core-Library-API#class-Int64-primitive">Int64</a>, &clamp=true )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns the progress of this number along the interval from a to b. Examples: <br>&nbsp;&nbsp;1.progress(1,5) -&gt; 0.00<br>&nbsp;&nbsp;2.progress(1,5) -&gt; 0.25<br>&nbsp;&nbsp;3.progress(1,5) -&gt; 0.50<br>&nbsp;&nbsp;4.progress(1,5) -&gt; 0.75<br>&nbsp;&nbsp;5.progress(1,5) -&gt; 1.00<br>&nbsp;&nbsp;2.progress(5,1) -&gt; 0.75<br></td></tr>
<tr>
<td>real&#95;bits()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>rol( nbits:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>ror( nbits:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>th()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns Nst, Nnd, Nrd, Nth as appropriate Example: <br>&nbsp;&nbsp;local n = 23<br>&nbsp;&nbsp;println n.th  # 23rd<br></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;power&#95;of&#95;2()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( [digits=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &binary, &hex, &octal )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;digit( &base64 )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Logical-OBprimitiveCB"><h2>class Logical [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-PrimitiveFormat-OBcompoundCB"><h2>class PrimitiveFormat [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a></td><td></td></tr>
<tr>
<td>create( n:<a href="Core-Library-API#class-Int-primitive">Int</a>, d:<a href="Core-Library-API#class-Int-primitive">Int</a>, sign:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, spaces:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, zeros:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, commas:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, binary:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, hex:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, percent:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>binary</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>commas</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>d</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>hex</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>n</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>percent</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>sign</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>spaces</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>zeros</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>fill()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>subset( &n, &sign, &spaces, &zeros, &commas )</td><td><a href="Core-Library-API#class-PrimitiveFormat-compound">PrimitiveFormat</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;PrimitiveFormat&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Real-OBprimitiveCB"><h2>class Real [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>acos()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>asin()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>atan()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>atan2( x:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Equivalent to atan2(this,x) </td></tr>
<tr>
<td>ceiling()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Real-primitive">Real</a>, high:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>cube&#95;root()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>exp()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][.D][%|,]<br>&nbsp;&nbsp;C-esque "[attributes][N][.D]" - most attributes must come<br>&nbsp;&nbsp;before optional "N.D" but can otherwise be in any order.<br>&nbsp;&nbsp;'%' and ',' can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces<br>&nbsp;&nbsp;',' - Add commas.<br>&nbsp;&nbsp;'%' - Format as percent with implied value = value &#42; 100.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>integer&#95;bits()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>is&#95;infinite()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true for positive OR negative infinity </td></tr>
<tr>
<td>is&#95;NaN()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Real-primitive">Real</a>, high:<a href="Core-Library-API#class-Real-primitive">Real</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>is&#95;string&#95;accurate&#95;at( decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a>, [buffer=null:<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Geometry-Library-API#class-Box-compound">Box</a>, b:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Graphics-Library-API#class-Color-compound">Color</a>, b:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
Assumes this Real is a progress value in the 0.0 to 1.0 range. Returns the position from 'a' to 'b' based on this progress. </td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Real-primitive">Real</a>, b:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Assumes this Real is a progress value in the 0.0 to 1.0 range. Returns the position from 'a' to 'b' based on this progress. </td></tr>
<tr>
<td>lerp( a:<a href="Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a>, b:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>log()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>log10()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>log2()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>, decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
decimal_places <br>&nbsp;&nbsp;-1 - minimum required to keep precision<br>&nbsp;&nbsp;&nbsp;0 - none (and no decimal point)<br>&nbsp;&nbsp;&gt;0 - decimal point + specified number of decimal digits<br></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Real-primitive">Real</a>, b:<a href="Core-Library-API#class-Real-primitive">Real</a>, &clamp=true )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns the progress of this number along the interval from a to b. Examples: <br>&nbsp;&nbsp;pi.progress(0,2&#42;pi) -&gt; 0.5<br></td></tr>
<tr>
<td>round()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Real---OBprimitiveCB"><h2>class Real32 [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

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
<td>atan2( x:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Equivalent to atan2(this,x) </td></tr>
<tr>
<td>ceiling()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, high:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>cube&#95;root()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>exp()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][.D][%|,]<br>&nbsp;&nbsp;C-esque "[attributes][N][.D]" - most attributes must come<br>&nbsp;&nbsp;before optional "N.D" but can otherwise be in any order.<br>&nbsp;&nbsp;'%' and ',' can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces<br>&nbsp;&nbsp;',' - Add commas.<br>&nbsp;&nbsp;'%' - Format as percent with implied value = value &#42; 100.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>integer&#95;bits()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is&#95;infinite()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true for positive OR negative infinity </td></tr>
<tr>
<td>is&#95;NaN()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, high:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>is&#95;string&#95;accurate&#95;at( decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a>, [buffer=null:<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
Assumes this Real32 is a progress value in the 0.0 to 1.0 range. Returns the position from 'a' to 'b' based on this progress. </td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, b:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Assumes this Real32 is a progress value in the 0.0 to 1.0 range. Returns the position from 'a' to 'b' based on this progress. </td></tr>
<tr>
<td>log()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>log10()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>log2()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>, decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
decimal_places <br>&nbsp;&nbsp;-1 - minimum required to keep precision<br>&nbsp;&nbsp;&nbsp;0 - none (and no decimal point)<br>&nbsp;&nbsp;&gt;0 - decimal point + specified number of decimal digits<br></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, b:<a href="Core-Library-API#class-Real32-primitive">Real32</a>, &clamp=true )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Returns the progress of this number along the interval from a to b. Example: <br>&nbsp;&nbsp;pi.progress(0,2&#42;pi) -&gt; 0.5<br></td></tr>
<tr>
<td>round()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Real---OBprimitiveCB"><h2>class Real64 [primitive]</h2></a>

incorporates <a href="Core-Library-API#class-CommonPrimitiveMethods-OBaspectCB">CommonPrimitiveMethods</a>, <a href="Core-Library-API#class-CommonPrimitiveMethodsOAOA$DataTypeCACA-OBaspectCB">CommonPrimitiveMethods<<$DataType>></a>
### Methods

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
<td>atan2( x:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Equivalent to atan2(this,x) </td></tr>
<tr>
<td>ceiling()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, high:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( high:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( low:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>cube&#95;root()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>digit&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>exp()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;SYNTAX: [+|-|0|,|%][N][.D][%|,]<br>&nbsp;&nbsp;C-esque "[attributes][N][.D]" - most attributes must come<br>&nbsp;&nbsp;before optional "N.D" but can otherwise be in any order.<br>&nbsp;&nbsp;'%' and ',' can come at beginning or at end.<br><br>&nbsp;&nbsp;'N' - Minimum whole digits before decimal point<br>&nbsp;&nbsp;'.' - Include decimal (fractional) value in output.<br>&nbsp;&nbsp;'D' - Number of digits after decimal point.<br><br>&nbsp;&nbsp;'+' - Always add leading +/- sign.<br>&nbsp;&nbsp;' ' - Insert any padding between sign and number.<br>&nbsp;&nbsp;'0' - Pad whole portion with 0's instead of spaces<br>&nbsp;&nbsp;',' - Add commas.<br>&nbsp;&nbsp;'%' - Format as percent with implied value = value &#42; 100.<br></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>integer&#95;bits()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>is&#95;infinite()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true for positive OR negative infinity </td></tr>
<tr>
<td>is&#95;NaN()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;between( low:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, high:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, &exclusive )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this value is between low and high. Inclusive unless 'exclusive' flag is 'true'. </td></tr>
<tr>
<td>is&#95;string&#95;accurate&#95;at( decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a>, [buffer=null:<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
Assumes this Real64 is a progress value in the 0.0 to 1.0 range. Returns the position from 'a' to 'b' based on this progress. </td></tr>
<tr>
<td>lerp( a:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, b:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Assumes this Real64 is a progress value in the 0.0 to 1.0 range. Returns the position from 'a' to 'b' based on this progress. </td></tr>
<tr>
<td>log()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>log10()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>log2()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>, decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
decimal_places <br>&nbsp;&nbsp;-1 - minimum required to keep precision<br>&nbsp;&nbsp;&nbsp;0 - none (and no decimal point)<br>&nbsp;&nbsp;&gt;0 - decimal point + specified number of decimal digits<br></td></tr>
<tr>
<td>progress( a:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, b:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, &clamp=true )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Returns the progress of this number along the interval from a to b. Examples: <br>&nbsp;&nbsp;pi.progress(0,2&#42;pi) -&gt; 0.5<br></td></tr>
<tr>
<td>round()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>sqrt()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( decimal_places:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Process.rogue
<a name="class-PosixProcess"><h2>class PosixProcess</h2></a>

extends <a href="Core-Library-API#class-Process">Process</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native25</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>args</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>input_writer</td><td><a href="IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>is_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( args:<a href="Collection-Library-API#class-String">String[]</a>, &readable, &writable, [is_blocking=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], &env )</td><td></td><td></td></tr>
<tr>
<td>init( cmd:<a href="Core-Library-API#class-String">String</a>, &readable, &writable, [is_blocking=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], &env )</td><td></td><td></td></tr>
<tr>
<td>finish()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>launch( &readable, &writable, &env )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>update&#95;io( &poll_blocks )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if we should keep updating </td></tr>
</table>


<a name="class-PosixProcessReader"><h2>class PosixProcessReader</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fd_reader</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>process</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( process:<a href="Core-Library-API#class-Process">Process</a>, fd:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Core-Library-API#class-PosixProcessReader">PosixProcessReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-Process"><h2>class Process</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( args:<a href="Collection-Library-API#class-String">String[]</a>, [readable=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [writable=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [is_blocking=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [env=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
<tr>
<td>create( cmd:<a href="Core-Library-API#class-String">String</a>, [readable=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [writable=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [is_blocking=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [env=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
<tr>
<td>run( args:<a href="Collection-Library-API#class-String">String[]</a>, [env=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [writable=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [echo=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>run( cmd:<a href="Core-Library-API#class-String">String</a>, [env=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [writable=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [echo=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>run( process:<a href="Core-Library-API#class-Process">Process</a> )</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>args</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>input_writer</td><td><a href="IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>is_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>error&#95;bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error&#95;string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exit&#95;code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>finish()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;running()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>launch( &readable, &writable, &env )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>output&#95;bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output&#95;string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>run()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>update&#95;io( &poll_blocks )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-ProcessEchoer"><h2>class ProcessEchoer</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error_buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>output_buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_bytes</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>process</td><td><a href="Core-Library-API#class-Process">Process</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( process:<a href="Core-Library-API#class-Process">Process</a> )</td><td></td><td></td></tr>
<tr>
<td>run()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>update&#95;io()</td><td></td><td></td></tr>
</table>


<a name="class-ProcessResult"><h2>class ProcessResult</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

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


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( exit_code:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, output_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a>, error_bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>error&#95;string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>output&#95;string()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>success()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32&gt;&gt;()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-WindowsProcess"><h2>class WindowsProcess</h2></a>

extends <a href="Core-Library-API#class-Process">Process</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native23</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>arg_string_utf16</td><td><a href="Codec-Library-API#class-UTF16String">UTF16String</a></td><td>
arg_string_utf16 must be kept for the duration of the process; allowing it to be GC'd can crash the process </td></tr>
<tr>
<td>args</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>error_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>exit_code</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>input_writer</td><td><a href="IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>is_blocking</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_finished</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output_reader</td><td><a href="IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>process_created</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( args:<a href="Collection-Library-API#class-String">String[]</a>, &readable, &writable, [is_blocking=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], &env )</td><td></td><td></td></tr>
<tr>
<td>init( cmd:<a href="Core-Library-API#class-String">String</a>, &readable, &writable, [is_blocking=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], &env )</td><td></td><td>
On Windows a cmd like:           "space separated.exe" "arg" Must be wrapped in extra quotes: ""space separated.exe" "arg"" </td></tr>
<tr>
<td>finish()</td><td><a href="Core-Library-API#class-ProcessResult">ProcessResult</a></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>launch( &readable, &writable, &env )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>update&#95;io()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if we should keep updating </td></tr>
</table>


<a name="class-WindowsProcessReader"><h2>class WindowsProcessReader</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native28</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>fill&#95;buffer()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Core-Library-API#class-WindowsProcessReader">WindowsProcessReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-WindowsProcessWriter"><h2>class WindowsProcessWriter</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native29</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>close&#95;pipe()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Core-Library-API#class-WindowsProcessWriter">WindowsProcessWriter</a></td><td></td></tr>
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
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
</table>


# Promise.rogue
<a name="class-Promise"><h2>class Promise</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>handler( on_success:Function(Variant)-&gt;Variant, on_failure:Function(Exception)-&gt;Variant )</td><td><a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>handlers</td><td><a href="Collection-Library-API#class-PromiseHandler">PromiseHandler[]</a></td><td></td></tr>
<tr>
<td>result</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>state</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( callback:Function((Function(Variant)-&gt;Variant)) )</td><td></td><td></td></tr>
<tr>
<td>init( callback:Function((Function(Variant)-&gt;Variant),(Function(Exception)-&gt;Variant)) )</td><td></td><td></td></tr>
<tr>
<td>execute&#95;handlers()</td><td></td><td></td></tr>
<tr>
<td>finally( callback:Function()-&gt;Variant )</td><td><a href="Core-Library-API#class-Promise">Promise</a></td><td></td></tr>
<tr>
<td>is&#95;pending()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;rejected()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;resolved()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;catch( on_failure:Function(Exception)-&gt;Variant )</td><td><a href="Core-Library-API#class-Promise">Promise</a></td><td></td></tr>
<tr>
<td>reject( error:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td></td><td></td></tr>
<tr>
<td>rejector()</td><td>Function(Exception)-&gt;Variant</td><td></td></tr>
<tr>
<td>resolve( result:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>resolver()</td><td>Function(Variant)-&gt;Variant</td><td></td></tr>
<tr>
<td>then( on_success:Function(Variant)-&gt;Variant, [on_failure=null:Function(Exception)-&gt;Variant] )</td><td><a href="Core-Library-API#class-Promise">Promise</a></td><td></td></tr>
</table>


<a name="class-PromiseHandler-OBcompoundCB"><h2>class PromiseHandler [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( on_success:Function(Variant)-&gt;Variant, on_failure:Function(Exception)-&gt;Variant )</td><td><a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>on_failure</td><td>Function(Exception)-&gt;Variant</td><td></td></tr>
<tr>
<td>on_success</td><td>Function(Variant)-&gt;Variant</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-PromiseHandler-compound">PromiseHandler</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;PromiseHandler&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="enum-PromiseState"><h2>enum PromiseState</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>PENDING</td><td>0</td><td></td></tr>
<tr>
<td>RESOLVED</td><td>1</td><td></td></tr>
<tr>
<td>REJECTED</td><td>2</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-PromiseState">PromiseState[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#enum-PromiseState">PromiseState</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#enum-PromiseState">PromiseState</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Range.rogue
<a name="class-RangeOAOA$DataTypeCACA-OBcompoundCB"><h2>class Range<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( type:<a href="Core-Library-API#enum-GlobalID">GlobalID</a>, first:$DataType, limit:$DataType, step_size:$DataType )</td><td><a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>first</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step_size</td><td>$DataType</td><td></td></tr>
<tr>
<td>type</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>last()</td><td>$DataType</td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Range&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeDownToOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeDownTo<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeDownToDataType-compound">RangeDownTo&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToDataType-compound">RangeDownTo&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToDataType-compound">RangeDownTo&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeDownTo&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Range&lt;&lt;$DataType&gt;&gt;&gt;&gt;()</td><td><a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeDownToGreaterThanOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeDownToGreaterThan<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeDownToGreaterThanDataType-compound">RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToGreaterThanDataType-compound">RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToGreaterThanDataType-compound">RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeDownToGreaterThan&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Range&lt;&lt;$DataType&gt;&gt;&gt;&gt;()</td><td><a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeDownToGreaterThanIteratorOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeDownToGreaterThanIterator<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToGreaterThanIteratorDataType-compound">RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeDownToGreaterThanIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeDownToIteratorOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeDownToIterator<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeDownToIteratorDataType-compound">RangeDownToIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeDownToIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeUpToOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeUpTo<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeUpToDataType-compound">RangeUpTo&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToDataType-compound">RangeUpTo&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToDataType-compound">RangeUpTo&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeUpTo&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Range&lt;&lt;$DataType&gt;&gt;&gt;&gt;()</td><td><a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeUpToIteratorOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeUpToIterator<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToIteratorDataType-compound">RangeUpToIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeUpToIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeUpToLessThanOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeUpToLessThan<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeUpToLessThanDataType-compound">RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( start:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToLessThanDataType-compound">RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>start</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToLessThanDataType-compound">RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeUpToLessThan&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Range&lt;&lt;$DataType&gt;&gt;&gt;&gt;()</td><td><a href="Core-Library-API#class-RangeDataType-compound">Range&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RangeUpToLessThanIteratorOAOA$DataTypeCACA-OBcompoundCB"><h2>class RangeUpToLessThanIterator<<$DataType>> [compound]</h2></a>

augments <a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( cur:$DataType, limit:$DataType, step:$DataType )</td><td><a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cur</td><td>$DataType</td><td></td></tr>
<tr>
<td>limit</td><td>$DataType</td><td></td></tr>
<tr>
<td>step</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-RangeUpToLessThanIteratorDataType-compound">RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Optional&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;$DataType[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RangeUpToLessThanIterator&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;list()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Recyclable.rogue
<a name="class-Recyclable-OBaspectCB"><h2>class Recyclable [aspect]</h2></a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on&#95;recycle()</td><td></td><td></td></tr>
</table>


# RecyclePool.rogue
<a name="class-RecyclePoolOAOA$DataTypeCACA-OBsingletonCB"><h2>class RecyclePool<<$DataType>> [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>available</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>acquire()</td><td>$DataType</td><td></td></tr>
<tr>
<td>on&#95;use()</td><td>$DataType</td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( object:$DataType )</td><td></td><td>
override with desired object cleanup </td></tr>
<tr>
<td>recycle( object:$DataType )</td><td></td><td></td></tr>
</table>


# Shared.rogue
<a name="class-SharedOAOA$DataTypeCACA-OBsingletonCB"><h2>class Shared<<$DataType>> [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>lookup</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[GlobalID:$DataType]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>get( id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td>$DataType</td><td></td></tr>
<tr>
<td>set( id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a>, value:$DataType )</td><td></td><td></td></tr>
</table>


# Signals.rogue
<a name="class-SignalConnection-OBcompoundCB"><h2>class SignalConnection [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
Use the ?=&gt; operator to create weakly referenced callbacks. 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, callback_w_args:Function(Variant), callback_noargs:Function() )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>create( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, group:<a href="Core-Library-API#class-OptionalDataType-compound">SignalID?</a>, callback:Function() )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>create( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, group:<a href="Core-Library-API#class-OptionalDataType-compound">SignalID?</a>, callback:Function(Variant) )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>resolve&#95;group( group:<a href="Core-Library-API#class-OptionalDataType-compound">SignalID?</a>, id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>callback_noargs</td><td>Function()</td><td></td></tr>
<tr>
<td>callback_w_args</td><td>Function(Variant)</td><td></td></tr>
<tr>
<td>group</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
<tr>
<td>signal_id</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( args:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>disconnect()</td><td></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;SignalConnection&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-SignalID-OBcompoundCB"><h2>class SignalID [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( global_id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(), &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(), group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(Variant), &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(Variant), group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>signal( [args=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;SignalID&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-SignalIDLookup-OBsingletonCB"><h2>class SignalIDLookup [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>global_id_lookup</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[GlobalID:SignalID]</a></td><td></td></tr>
<tr>
<td>name_lookup</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[SignalID:String]</a></td><td></td></tr>
<tr>
<td>next_signal_id</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>string_key_lookup</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[String:SignalID]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>get( global_id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
<tr>
<td>get( string_key:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-SignalID-compound">SignalID</a></td><td></td></tr>
</table>


<a name="class-Signals-OBsingletonCB"><h2>class Signals [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>one_time_connections</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[SignalID:SignalConnection[]]</a></td><td></td></tr>
<tr>
<td>standard_connections</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[SignalID:SignalConnection[]]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>disconnect( connection:<a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a> )</td><td></td><td></td></tr>
<tr>
<td>disconnect( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>disconnect( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;group( group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td>
Disconnects all signal connections that have the given group. </td></tr>
<tr>
<td>dispatch( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, [args=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td></td><td></td></tr>
<tr>
<td>on( connection:<a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, callback:Function(), [group=null:<a href="Core-Library-API#class-OptionalDataType-compound">SignalID?</a>], &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on( signal_id:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, callback:Function(Variant), [group=null:<a href="Core-Library-API#class-OptionalDataType-compound">SignalID?</a>], &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>remove&#95;invalid&#95;connections()</td><td></td><td>
Invalid connections are automatically removed during signal dispatch, but remove_invalid_connections can be manually called to examine every connection. </td></tr>
</table>


<a name="class-SignalsOAOA$EnumTypeCACA-OBaspectCB"><h2>class Signals<<$EnumType>> [aspect]</h2></a>


### Description
Incorporate into enum type, e.g. 'enum MyEnum : Signals&lt;&lt;MyEnum&gt;&gt; ...'. Use the ?=&gt; operator to create weakly referenced callbacks. 
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>lookup</td><td><a href="Collection-Library-API#class-SignalID">SignalID[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>disconnect&#95;signal&#95;group()</td><td></td><td></td></tr>
<tr>
<td>signal&#95;id&#95;lookup()</td><td><a href="Collection-Library-API#class-SignalID">SignalID[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>disconnect&#95;signals()</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;signal( connection:<a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a> )</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;signals( group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(), &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(), group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(Variant), &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>on&#95;signal( callback:Function(Variant), group:<a href="Core-Library-API#class-SignalID-compound">SignalID</a>, &once )</td><td><a href="Core-Library-API#class-SignalConnection-compound">SignalConnection</a></td><td></td></tr>
<tr>
<td>signal( [args=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td></td><td></td></tr>
</table>


# Span.rogue
<a name="class-Span-OBcompoundCB"><h2>class Span [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( index:<a href="Core-Library-API#class-Int-primitive">Int</a>, count:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Span-compound">Span</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>i2()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>limit()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-Span-compound">Span</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Span&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>unleft( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Span-compound">Span</a></td><td></td></tr>
<tr>
<td>unright( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Span-compound">Span</a></td><td></td></tr>
</table>


# StackTrace.rogue
<a name="class-StackTrace"><h2>class StackTrace</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>frames</td><td><a href="Collection-Library-API#class-StackTraceFrame">StackTraceFrame[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>discard&#95;exception&#95;frames( exception_type_name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>display()</td><td></td><td></td></tr>
<tr>
<td>filename( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>line( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>procedure( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-StackTraceFrame-OBcompoundCB"><h2>class StackTraceFrame [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( procedure:<a href="Core-Library-API#class-String">String</a>, filename:<a href="Core-Library-API#class-String">String</a>, line:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-StackTraceFrame-compound">StackTraceFrame</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>filename</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>procedure</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-StackTraceFrame-compound">StackTraceFrame</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;StackTraceFrame&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( left_w:<a href="Core-Library-API#class-Int-primitive">Int</a>, right_w:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# String.rogue
<a name="class-String"><h2>class String</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Recyclable-OBaspectCB">Recyclable</a>, <a href="IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>create( data:<a href="Collection-Library-API#class-Character">Character[]</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a>, [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exists( string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false if the string is null or empty; otherwise returns true. </td></tr>
<tr>
<td>operator&#42;( left:<a href="Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator&#42;( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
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
<td>operator&lt;&gt;( a:<a href="Core-Library-API#class-String">String</a>, b:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( a:<a href="Core-Library-API#class-String">String</a>, b:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>at_newline</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
in whole characters </td></tr>
<tr>
<td>cursor_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
in characters </td></tr>
<tr>
<td>cursor_offset</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
in bytes </td></tr>
<tr>
<td>data</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>hashcode</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>indent</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is_ascii</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
makes indexing easier if true </td></tr>
<tr>
<td>is_immutable</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( _data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, count:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
'_data' must be valid UTF-8. </td></tr>
<tr>
<td>init( byte_capacity:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>init( character:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>after( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns the substring of this string that occurs after the given index. <br><br>Equivalent to `from(index+1)`. </td></tr>
<tr>
<td>after( span:<a href="Core-Library-API#class-Span-compound">Span</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;any( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;any( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;prefix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>after&#95;prefix( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>appending( other:<a href="Core-Library-API#class-String">String</a>, [spacer=" ":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
If this string is empty then 'other' is returned. Otherwise, 'this+spacer+other' is returned. </td></tr>
<tr>
<td>before( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns the substring of this string that occur before the given index. <br><br>Equivalent to ''leftmost(index)''. </td></tr>
<tr>
<td>before( span:<a href="Core-Library-API#class-Span-compound">Span</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before&#95;first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before&#95;first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before&#95;last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before&#95;last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before&#95;suffix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>before&#95;suffix( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>begins&#95;with( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>begins&#95;with( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>byte&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>byte( byte_index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>capacity()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>capitalized()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>centered( spaces:<a href="Core-Library-API#class-Int-primitive">Int</a>, [fill=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>clipped( &left=0, &right=0 )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Removes the specified number of characters from the left and/or right sides of this string and returns the result. </td></tr>
<tr>
<td>cloned()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>compare&#95;to( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>contains( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( substring:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains&#95;at( substring:<a href="Core-Library-API#class-String">String</a>, at_index:<a href="Core-Library-API#class-Int-primitive">Int</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains&#95;pattern( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this string contains the pattern "*&lt;pattern&gt;*" - in other words any number of characters can come before and after the matching pattern. <br><br>The pattern is matched literally apart from the following special sequences and behavior: <br>&nbsp;&nbsp;&#42;    - Matches any number of characters.<br>&nbsp;&nbsp;?    - Matches any single character.<br>&nbsp;&nbsp;$    - Like '&#42;' but discards leading whitespace; is used as a marker in extract&#95;string(s).<br>&nbsp;&nbsp;$(I) - Matches an integer character sequence.<br>&nbsp;&nbsp;$(R) - Matches a real number character sequence.<br>&nbsp;&nbsp;$(#) - Matches a single digit 0-9<br>&nbsp;&nbsp;$($) - Matches a single literal '$'.<br>&nbsp;&nbsp;' '  - A space matches 1 or more spaces and tabs.<br><br>Finally, extra whitespace in this string that isn't matched in the pattern string is ignored as long as the whitespace doesn't have alphanumeric characters on both sides. <br><br>For example, "a += c".contains_pattern("a+=c") -&gt; true For example, "a b c".contains_pattern("abc") -&gt; false </td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count( look_for:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count( look_for:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>decode&#95;base64()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>discard&#95;from( i1:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>ends&#95;with( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ends&#95;with( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>equals( other:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>extract&#95;indentation()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string consisting of this string's leading spaces and tabs. </td></tr>
<tr>
<td>extract&#95;string( format:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Extracts the string corresponding to the first '$' marker in the given format pattern. <br><br>The format pattern is matched literally apart from the following special sequences and behavior: <br>&nbsp;&nbsp;&#42;    - Matches any number of characters.<br>&nbsp;&nbsp;?    - Matches any single character.<br>&nbsp;&nbsp;$    - Like '&#42;' but discards leading whitespace; is used as a marker in extract&#95;string(s).<br>&nbsp;&nbsp;$(I) - Matches an integer character sequence.<br>&nbsp;&nbsp;$(R) - Matches a real number character sequence.<br>&nbsp;&nbsp;$(#) - Matches a single digit 0-9<br>&nbsp;&nbsp;$($) - Matches a single literal '$'.<br>&nbsp;&nbsp;' '  - A space matches 1 or more spaces and tabs.<br><br>Finally, extra whitespace in this string that isn't matched in the pattern string is ignored as long as the whitespace doesn't have alphanumeric characters on both sides. <br><br>EXAMPLE <br>&nbsp;&nbsp;println "&lt;tag name='abc'/&gt;".extract&#95;string( "&#42;'$'&#42;" )<br>&nbsp;&nbsp;# prints: abc<br></td></tr>
<tr>
<td>extract&#95;strings( format:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Extracts multiple strings, each corresponding to a '$' marker in the format pattern. See extract_string() for additional details. <br><br>EXAMPLE <br>&nbsp;&nbsp;println "position = (x,4)".extract&#95;strings( "&#42;($,$)" )<br>&nbsp;&nbsp;# prints: [x,4]<br></td></tr>
<tr>
<td>extract&#95;strings( format:<a href="Core-Library-API#class-String">String</a>, results:<a href="Collection-Library-API#class-String">String[]</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>first()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>from( i1:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from( i1:<a href="Core-Library-API#class-Int-primitive">Int</a>, i2:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from&#95;first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from&#95;first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from&#95;last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>from&#95;last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>immutable&#95;clone()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>indented( spaces:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>insert( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>is&#95;integer()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;number()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;real()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;valid&#95;email()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>iterator()</td><td><a href="Core-Library-API#class-StringIterator-compound">StringIterator</a></td><td></td></tr>
<tr>
<td>justified( spaces:<a href="Core-Library-API#class-Int-primitive">Int</a>, [fill=' ':<a href="Core-Library-API#class-Character-primitive">Character</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>last()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>leftmost( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>leftmost&#95;common&#95;substring&#95;count( other:<a href="Core-Library-API#class-String">String</a>, [max_count=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>locate( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, [optional_i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>locate( other:<a href="Core-Library-API#class-String">String</a>, [optional_i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>locate&#95;last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, [starting_index=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>locate&#95;last( other:<a href="Core-Library-API#class-String">String</a>, [starting_index=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>locate&#95;nth( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, n:<a href="Core-Library-API#class-Int-primitive">Int</a>, [optional_i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td>
n=1 finds the first match from the left side (or optional first index), etc. </td></tr>
<tr>
<td>locate&#95;nth( other:<a href="Core-Library-API#class-String">String</a>, n:<a href="Core-Library-API#class-Int-primitive">Int</a>, [optional_i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td>
n=1 finds the first match from the left side (or optional first index), etc. </td></tr>
<tr>
<td>locate&#95;nth&#95;last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, n:<a href="Core-Library-API#class-Int-primitive">Int</a>, [optional_i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td>
n=1 finds the first match from the right side (or optional first index), etc. </td></tr>
<tr>
<td>locate&#95;nth&#95;last( other:<a href="Core-Library-API#class-String">String</a>, n:<a href="Core-Library-API#class-Int-primitive">Int</a>, [optional_i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td>
n=1 finds the first match from the right side (or optional first index), etc. </td></tr>
<tr>
<td>locate&#95;pattern( pattern:<a href="Core-Library-API#class-String">String</a>, [i1=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], &ignore_case )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Span?</a></td><td>
EXAMPLE <br>&nbsp;&nbsp;"ab cd ef gh ij".locate&#95;pattern("cd $ gh") -&gt; Span(3,8)<br></td></tr>
<tr>
<td>matches&#95;pattern( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this string matches the given pattern. <br><br>The pattern is matched literally apart from the following special sequences and behavior: <br>&nbsp;&nbsp;&#42;    - Matches any number of characters.<br>&nbsp;&nbsp;?    - Matches any single character.<br>&nbsp;&nbsp;$    - Like '&#42;' but discards leading whitespace; is used as a marker in extract&#95;string(s).<br>&nbsp;&nbsp;$(I) - Matches an integer character sequence.<br>&nbsp;&nbsp;$(R) - Matches a real number character sequence.<br>&nbsp;&nbsp;$(#) - Matches a single digit 0-9<br>&nbsp;&nbsp;$($) - Matches a single literal '$'.<br>&nbsp;&nbsp;' '  - A space matches 1 or more spaces and tabs.<br><br>Finally, extra whitespace in this string that isn't matched in the pattern string is ignored as long as the whitespace doesn't have alphanumeric characters on both sides. <br><br>For example, "a += c".matches_pattern("a+=c") -&gt; true For example, "a b c".matches_pattern("abc") -&gt; false </td></tr>
<tr>
<td>on&#95;recycle()</td><td></td><td></td></tr>
<tr>
<td>pluralized( quantity:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a pluralized form of this string. <br><br>This string may be of the form "singlar" or "singlar/plural", where both singular and plural parts may contain a "#" to indicate where the given ''quantity'' should be inserted. <br><br>If the string only contains the "singular" part, first a substring of the form "(s)" or "(es)" (etc.) is looked for. If that exists, it is included in the result if the string is plural and omitted if the string is singular. <br><br>If there is no "(s)" (etc.) then either "s" or "es" is inserted after the last letter - "es" is used only when the last letter is an "s" already. <br><br>Examples: <br><br>&nbsp;&nbsp;"cat".pluralized(1)   # returns: cat<br>&nbsp;&nbsp;"cat".pluralized(2)   # returns: cats<br>&nbsp;&nbsp;"My # glass.".pluralized(1)  # returns: My 1 glass.<br>&nbsp;&nbsp;"My # glass.".pluralized(2)  # returns: My 2 glasses.<br>&nbsp;&nbsp;"a thief./# thieves".pluralized(1)   # returns: a thief.<br>&nbsp;&nbsp;"a thief./# thieves".pluralized(40)  # returns: 40 thieves.<br>&nbsp;&nbsp;"# match(es) found".pluralized(1)    # returns: 1 match found<br>&nbsp;&nbsp;"# match(es) found".pluralized(0)    # returns: 0 matches found<br></td></tr>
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
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="StandardMacros-Library-API#class-RogueConstCharPointer-compound">RogueConstCharPointer</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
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
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="Core-Library-API#class-StringReader">StringReader</a></td><td></td></tr>
<tr>
<td>remove&#95;first()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>remove&#95;last()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>replacing( look_for:<a href="Core-Library-API#class-Character-primitive">Character</a>, replace_with:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>replacing( look_for:<a href="Core-Library-API#class-Character-primitive">Character</a>, replace_with:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a modified string where all instances of ''look_for'' are replaced with ''replace_with''. </td></tr>
<tr>
<td>replacing( look_for:<a href="Core-Library-API#class-String">String</a>, replace_with:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a modified string where all instances of ''look_for'' are replaced with ''replace_with''. </td></tr>
<tr>
<td>replacing&#95;at( index:<a href="Core-Library-API#class-Int-primitive">Int</a>, n:<a href="Core-Library-API#class-Int-primitive">Int</a>, replace_with:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>replacing&#95;pattern( search_pattern:<a href="Core-Library-API#class-String">String</a>, replacement_pattern:<a href="Core-Library-API#class-String">String</a>, [parens="()":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Search pattern has same "$*?" wildcard format as .extract_strings(): <br>&nbsp;&nbsp;- '$' acts as '&#42;' but also denotes a piece to be extracted.<br>Replacement pattern contains '$' to denote implicitly-paired points of substitution '$(0)' etc. to indicate the 0th, etc. extracted value. '$()' can be used to escape the special meaning of a successive '(0)' and '$($)' can be written to indicate a literal '$'. <br><br>If this string contains line breaks then the search is performed on separate lines in order to avoid excessive search times by wildcards. <br><br>Examples: <br>&nbsp;&nbsp;"Alice and Bob".replacing&#95;pattern( "$ and $", "$ &amp; $" ) -&gt; "Alice &amp; Bob"<br>&nbsp;&nbsp;"Alice and Bob".replacing&#95;pattern( "$ and $", "$(1) and $(0)" ) -&gt; "Bob and Alice"<br></td></tr>
<tr>
<td>reserve( additional_bytes:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>reverse()</td><td></td><td>
Reverses the characters in this mutable String. </td></tr>
<tr>
<td>reversed()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>rightmost( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>rightmost&#95;common&#95;substring&#95;count( other:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>rot13( [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Lightweight obfuscation. Rotates letters by 13 characters and numerical digits by 5. Apply it once to obfuscate a string; apply it a second time to return to the original. </td></tr>
<tr>
<td>rot47( [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Lightweight obfuscation. Rotates ASCII characters 32..125 (excludes '~') by 47 characters. Apply it once to obfuscate a string; apply it a second time to return to the original. </td></tr>
<tr>
<td>set&#95;cursor( character_index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
Sets this string's cursor_offset (in bytes) and cursor_index (in characters) </td></tr>
<tr>
<td>set&#95;indent( indent:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>split()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Splits the string on whitespace </td></tr>
<tr>
<td>split( group_size:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Splits this string into groups of size 'group_size'. Specify a negative to begin grouping on the left or positive to begin grouping on the right. <br><br>Examples: <br>&nbsp;&nbsp;"ABCDEFGH".split(-3) -&gt; ["ABC","DEF","GH"]<br>&nbsp;&nbsp;"ABCDEFGH".split(3)  -&gt; ["AB","CDE","FGH"]<br>&nbsp;&nbsp;println 2000-&gt;String(&amp;binary).split(4).join(' ')<br>&nbsp;&nbsp;&nbsp;&nbsp;# 0000 0000 0000 0000 0000 0111 1101 0000<br></td></tr>
<tr>
<td>split( separator:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>split( separator:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>split&#95;identifiers( [result=null:<a href="Collection-Library-API#class-String">String[]</a>] )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>substring( i1:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>substring( i1:<a href="Core-Library-API#class-Int-primitive">Int</a>, n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>substring( span:<a href="Core-Library-API#class-Span-compound">Span</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>tidied()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Trims whitespace on either end and replaces interior runs of one or more spaces and/or tabs with single spaces. </td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&#95;camel&#95;case()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns this string converted into "camelCase". Useful for converting programming identifiers from other formats into camelCase format. </td></tr>
<tr>
<td>to&#95;definition&#95;case()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns this string converted into "DEFINITION_CASE". Useful for converting programming identifiers from other formats into DEFINITION_CASE format. </td></tr>
<tr>
<td>to&#95;lowercase()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;pascal&#95;case()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns this string converted into "PascalCase". Useful for converting programming identifiers from other formats into PascalCase format. </td></tr>
<tr>
<td>to&#95;plain&#95;ascii()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Converts or strips any non-ASCII Unicode. - Converts letters with diacritical marks to plain ASCII letters (ä -&gt; a). - Converts some other letter-like symbols into letters. - Strips out any other characters with Unicode values greater than 127. </td></tr>
<tr>
<td>to&#95;serpent&#95;case()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns this string converted into "serpent_case". Useful for converting programming identifiers from other formats into serpent_case format. </td></tr>
<tr>
<td>to&#95;title&#95;case()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns this string converted into "Title Case". Useful for converting programming identifiers from other formats into Title Case format. </td></tr>
<tr>
<td>to&#95;uppercase()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;utf8()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32&gt;&gt;( [base=10:<a href="Core-Library-API#class-Int-primitive">Int</a>], [from=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int64&gt;&gt;( [base=10:<a href="Core-Library-API#class-Int-primitive">Int</a>], [from=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;( [base=10:<a href="Core-Library-API#class-Int-primitive">Int</a>], [from=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real32&gt;&gt;( [from=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real64&gt;&gt;( [from=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;( [from=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&#95;escaped&#95;ascii( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;escaped&#95;unicode( [additional_characters_to_escape="":<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>trim( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Trims 'n' characters from both ends. </td></tr>
<tr>
<td>trimmed()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Trim white spaces on both ends </td></tr>
<tr>
<td>unescaped( [result=null:<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Replaces Rogue escape sequences with the characters they represent. <br><br>\ch       -&gt; ch \b        -&gt; BACKSPACE (Character 8) \e        -&gt; ESCAPE    (Character 27) \f        -&gt; FORM FEED (Character 12) \n        -&gt; NEWLINE   (Character 10) \r        -&gt; RETURN    (Character 13) \t        -&gt; TAB       (Character 9) \v        -&gt; V-TAB     (Character 11) \0        -&gt; NULL      (Character 0) \xHH      -&gt; Character(0xHH) \uHHHH    -&gt; Character(0xHHHH) \[HHHHHH] -&gt; Character(0xHHHHHH)  (H can be 1-6 hex digits) </td></tr>
<tr>
<td>unleft( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
"abc".unleft(1) -&gt; bc </td></tr>
<tr>
<td>unright( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
"abc".unright(1) -&gt; ab </td></tr>
<tr>
<td>up&#95;to&#95;first( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>up&#95;to&#95;first( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>up&#95;to&#95;last( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>up&#95;to&#95;last( st:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>with&#95;prefix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that begins with the given character. If this string already begins with the given character then this string is returned unchanged. </td></tr>
<tr>
<td>with&#95;prefix( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that begins with the given text. If this string already begins with the given text then this string is returned unchanged. </td></tr>
<tr>
<td>with&#95;suffix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that ends with the given character. If this string already ends with the given character then this string is returned unchanged. </td></tr>
<tr>
<td>with&#95;suffix( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Returns a string that ends with the given text. If this string already ends with the given text then this string is returned unchanged. </td></tr>
<tr>
<td>without&#95;suffix( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Like before_suffix() but removes multiple copies of the given character. </td></tr>
<tr>
<td>without&#95;suffix( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Like before_suffix() but removes multiple copies of the given string. </td></tr>
<tr>
<td>word&#95;wrap( width:<a href="Core-Library-API#class-Int-primitive">Int</a>, [allow_break_after=null:<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Returns a word-wrapped version of this string as a list of lines. Existing newlines characters will cause a new line to begin immediately.  Spaces immediately following existing newline characters are preserved. </td></tr>
<tr>
<td>word&#95;wrapped( width:<a href="Core-Library-API#class-Int-primitive">Int</a>, [allow_break_after=null:<a href="Core-Library-API#class-String">String</a>], [buffer=String():<a href="Core-Library-API#class-String">String</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Prints a word-wrapped version of this string to the given String.  Existing newlines characters will cause a new line to begin immediately.  Spaces immediately following existing newline characters are preserved. </td></tr>
</table>


<a name="class-StringIterator-OBcompoundCB"><h2>class StringIterator [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-StringIterator-compound">StringIterator</a></td><td></td></tr>
<tr>
<td>create( string:<a href="Core-Library-API#class-String">String</a>, position:<a href="Core-Library-API#class-Int-primitive">Int</a>, count:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-StringIterator-compound">StringIterator</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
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
<td>operator==( other:<a href="Core-Library-API#class-StringIterator-compound">StringIterator</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Character?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;StringIterator&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-StringReader"><h2>class StringReader</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( string:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Core-Library-API#class-StringReader">StringReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Character">Character[]</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# StringEncoding.rogue
<a name="enum-StringEncoding"><h2>enum StringEncoding</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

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


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-StringEncoding">StringEncoding[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#enum-StringEncoding">StringEncoding</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#enum-StringEncoding">StringEncoding</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# StringPool.rogue
<a name="class-StringPool-OBsingletonCB"><h2>class StringPool [singleton]</h2></a>

extends <a href="Core-Library-API#class-RecyclePoolDataType-singleton">RecyclePool&lt;&lt;String&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>available</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


# TypeID.rogue
<a name="class-TypeID-OBcompoundCB"><h2>class TypeID [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-TypeID-compound">TypeID</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>attributes()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>base&#95;class()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>base&#95;type&#95;count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>base&#95;type( i:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>class&#95;data&#95;index()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>create&#95;object()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>create&#95;object&lt;&lt;$AsType&gt;&gt;()</td><td>$AsType</td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>find&#95;global&#95;method( name_or_sig:<a href="Core-Library-API#class-String">String</a>, [arg_count=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find&#95;global&#95;property( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>find&#95;method( method_list:<a href="Collection-Library-API#class-MethodInfo">MethodInfo[]</a>, name_or_sig:<a href="Core-Library-API#class-String">String</a>, [arg_count=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find&#95;method( name_or_sig:<a href="Core-Library-API#class-String">String</a>, [arg_count=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="Introspection-Library-API#class-MethodInfo">MethodInfo</a></td><td></td></tr>
<tr>
<td>find&#95;property( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>find&#95;property( property_list:<a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a>, name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">PropertyInfo?</a></td><td></td></tr>
<tr>
<td>global&#95;methods()</td><td><a href="Collection-Library-API#class-MethodInfo">MethodInfo[]</a></td><td></td></tr>
<tr>
<td>global&#95;properties()</td><td><a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a></td><td></td></tr>
<tr>
<td>instance&#95;of( ancestor:<a href="Core-Library-API#class-TypeID-compound">TypeID</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>instance&#95;of( ancestor:<a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;aspect()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;compound()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;enum()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;object()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;primitive()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;singleton()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>library&#95;context&#95;name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>methods()</td><td><a href="Collection-Library-API#class-MethodInfo">MethodInfo[]</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-TypeID-compound">TypeID</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>properties()</td><td><a href="Collection-Library-API#class-PropertyInfo">PropertyInfo[]</a></td><td></td></tr>
<tr>
<td>set&#95;singleton( new_value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>singleton()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TypeID&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;TypeInfo&gt;&gt;()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Variant.rogue
<a name="class-UsableValidatedVariantTableKey-OBcompoundCB"><h2>class UsableValidatedVariantTableKey [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, [force_string_keys=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-UsableValidatedVariantTableKey-compound">UsableValidatedVariantTableKey</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-UsableValidatedVariantTableKey-compound">UsableValidatedVariantTableKey</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>string</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( key:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-UsableValidatedVariantTableKey-compound">UsableValidatedVariantTableKey</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;UsableValidatedVariantTableKey&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Variant-OBcompoundCB"><h2>class Variant [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create&#95;list()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td>
Convenience syntax: @[] is equivalent to Variant.create_list() </td></tr>
<tr>
<td>create&#95;table()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td>
Convenience syntax: @{} is equivalent to Variant.create_table() </td></tr>
<tr>
<td>create( value:<a href="Collection-Library-API#class-RogueVariantRogueVariant">[Variant:Variant]</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Quad32-compound">Quad32</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Collection-Library-API#class-Variant">Variant[]</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native2</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>box</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>byte</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>character</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>circle</td><td><a href="Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>color</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>degrees</td><td><a href="Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>global_id</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>int32</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>int64</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>integer</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>line</td><td><a href="Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>logical</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>object</td><td><a href="Core-Library-API#class-Object">Object</a></td><td>
Can't be mixed into the primitives union due to GC constraints </td></tr>
<tr>
<td>quad32</td><td><a href="Geometry-Library-API#class-Quad32-compound">Quad32</a></td><td></td></tr>
<tr>
<td>radians</td><td><a href="Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>real</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>real32</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>real64</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>triangle</td><td><a href="Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>type</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>xorint</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>xy</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xyz</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>xyzw</td><td><a href="Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>add&#95;all( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>as&#95;list()</td><td><a href="Collection-Library-API#class-Variant">Variant[]</a></td><td>
If this value .is_list, returns the backing Variant[] list; otherwise returns null. </td></tr>
<tr>
<td>as&#95;string()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
If this value .is_string, returns the backing String; otherwise returns null. <br><br>&nbsp;&nbsp;Variant     | -&gt;String  |  .as&#95;string<br>&nbsp;&nbsp;------------|-----------|------------<br>&nbsp;&nbsp;null        | "null"    | null<br>&nbsp;&nbsp;undefined   | ""        | null<br>&nbsp;&nbsp;"ABC"       | "ABC"     | ABC<br>&nbsp;&nbsp;[3,4]       | "[3,4]"   | null<br>&nbsp;&nbsp;{x:22}      | "{x:22}"  | null<br></td></tr>
<tr>
<td>as&#95;table()</td><td><a href="Collection-Library-API#class-RogueVariantRogueVariant">[Variant:Variant]</a></td><td>
If this value .is_table, returns the backing [Variant:Variant] table; otherwise returns null. </td></tr>
<tr>
<td>at( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>compressed()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>contains( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>decode&#95;indexed( id_table:<a href="Codec-Library-API#class-ValueIDLookupTable">ValueIDLookupTable</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>decompressed()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>disconnect&#95;on&#95;change( key:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>disconnect&#95;on&#95;change( path:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td></td><td></td></tr>
<tr>
<td>encode&#95;indexed( id_table_builder:<a href="Codec-Library-API#class-ValueIDTableBuilder">ValueIDTableBuilder</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>ensure&#95;list( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>ensure&#95;table( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>entries()</td><td><a href="Collection-Library-API#class-TableEntriesIteratorKeyTypeValueType-compound">TableEntriesIterator&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>entry( key:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
<tr>
<td>entry( path:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>first()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>first( query:Function(Variant)-&gt;Logical )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>get( key:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td>
Make sure that Characters get mapped to Strings, not Ints </td></tr>
<tr>
<td>get( key:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>get( key:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>insert( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, [before_index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>is&#95;anchor()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;box()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;byte()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;character()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;circle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;collection()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;color()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;degrees()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;empty()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;file()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;geometry()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;global&#95;id()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;int()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;int32()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;int64()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;integer()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;line()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;list()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;logical()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;null()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;number()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;object()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;quad()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;radians()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;real()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;real32()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;real64()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;string()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;table()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;triangle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;undefined()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;xorint()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;xy()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;xyz()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;xyzw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keys()</td><td><a href="Collection-Library-API#class-TableKeysIteratorKeyTypeValueType-compound">TableKeysIterator&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>last()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>last( query:Function(Variant)-&gt;Logical )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>locate( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, [i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>locate&#95;last( value:<a href="Core-Library-API#class-Variant-compound">Variant</a>, [i1=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>map&#95;list&lt;&lt;$NewListElementType&gt;&gt;( [fn=null:Function(Variant)-&gt;$NewListElementType] )</td><td>$NewListElementType[]</td><td></td></tr>
<tr>
<td>map&#95;table&lt;&lt;$NewTableType&gt;&gt;( [fn=null:Function(Variant,Variant,$NewTableType)] )</td><td>$NewTableType</td><td></td></tr>
<tr>
<td>on&#95;change( key:<a href="Core-Library-API#class-String">String</a>, global_id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;change( key:<a href="Core-Library-API#class-String">String</a>, signal:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;change( path:<a href="Core-Library-API#enum-GlobalID">GlobalID</a>, global_id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;change( path:<a href="Core-Library-API#enum-GlobalID">GlobalID</a>, signal:<a href="Core-Library-API#class-SignalID-compound">SignalID</a> )</td><td></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator&amp;( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator:&lt;&lt;:( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;&gt;:( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator^( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator|( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator~( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>or&#95;default( default_value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>remove&#95;first()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>remove&#95;last()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>remove( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>remove&#95;at( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>reserve( additional_elements:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( n:<a href="Core-Library-API#class-Int-primitive">Int</a>, [default_value=0:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td></td><td>
Resizes this list to contain 'n' elements. Any new elements are set to 'default_value.cloned'. </td></tr>
<tr>
<td>set( index:<a href="Core-Library-API#class-Int-primitive">Int</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>set( key:<a href="Core-Library-API#class-Character-primitive">Character</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td>
Make sure that Characters get mapped to Strings, not Ints </td></tr>
<tr>
<td>set( key:<a href="Core-Library-API#class-String">String</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>set( key:<a href="Core-Library-API#class-Variant-compound">Variant</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>sort( compare_fn:Function(Variant,Variant)-&gt;Logical )</td><td></td><td>
'compare_fn' should return true if the first parameter should be positioned before the second parameter. The values passed will be keys for a Variant Table or elements for a Variant List. </td></tr>
<tr>
<td>to&lt;&lt;$Type&gt;&gt;()</td><td>$Type</td><td></td></tr>
<tr>
<td>to&lt;&lt;Anchor&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Box&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte&gt;&gt;()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character&gt;&gt;()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Circle&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Color&gt;&gt;()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Degrees&gt;&gt;()</td><td><a href="Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;File&gt;&gt;()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;GlobalID&gt;&gt;()</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32&gt;&gt;()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int64&gt;&gt;()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Line&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Quad32&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Quad32-compound">Quad32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Quad&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Radians&gt;&gt;()</td><td><a href="Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real32&gt;&gt;()</td><td><a href="Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real64&gt;&gt;()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Triangle&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XorInt&gt;&gt;()</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZ&gt;&gt;()</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZW&gt;&gt;()</td><td><a href="Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>to&#95;list&lt;&lt;$DataType&gt;&gt;()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&#95;optional&lt;&lt;$Type&gt;&gt;()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">$Type?</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;JSON&gt;&gt;( &formatted, &omit_commas )</td><td><a href="Codec-Library-API#class-JSON">JSON</a></td><td></td></tr>
<tr>
<td>to&#95;compatible&#95;values( other:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td>(Variant,Variant)</td><td></td></tr>
<tr>
<td>to&#95;json( &formatted, &omit_commas )</td><td><a href="Codec-Library-API#class-JSON">JSON</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>values()</td><td><a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;Variant,Variant&gt;&gt;</a></td><td></td></tr>
<tr>
<td>write&#95;json( builder:<a href="Codec-Library-API#class-JSON">JSON</a>, &formatted, &omit_commas, &ending_newline=true )</td><td></td><td></td></tr>
<tr>
<td>write&#95;json&#95;character( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, builder:<a href="Codec-Library-API#class-JSON">JSON</a> )</td><td></td><td></td></tr>
<tr>
<td>write&#95;json&#95;string( st:<a href="Core-Library-API#class-String">String</a>, builder:<a href="Codec-Library-API#class-JSON">JSON</a> )</td><td></td><td></td></tr>
<tr>
<td>xorint&#95;encoded()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td>
Returns a duplicate of this Variant graph with any Int values converted into XorInt instead (which hides those values from runtime memory scanners). The resulting XorInts can be used just like Ints. </td></tr>
</table>


# VariantEntry.rogue
<a name="class-VariantEntry-OBcompoundCB"><h2>class VariantEntry [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( variant:<a href="Core-Library-API#class-Variant-compound">Variant</a>, key:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
<tr>
<td>create( variant:<a href="Core-Library-API#class-Variant-compound">Variant</a>, path:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
<tr>
<td>create( variant:<a href="Core-Library-API#class-Variant-compound">Variant</a>, path:<a href="Core-Library-API#class-String">String</a>, key:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>key</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>path</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>variant</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>context()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>id()</td><td><a href="Core-Library-API#class-VariantEntryID-compound">VariantEntryID</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>set( value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Box&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character&gt;&gt;()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;VariantEntry&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;VariantEntryID&gt;&gt;()</td><td><a href="Core-Library-API#class-VariantEntryID-compound">VariantEntryID</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-VariantEntryID-OBcompoundCB"><h2>class VariantEntryID [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-VariantEntryID-compound">VariantEntryID</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>entry()</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-VariantEntryID-compound">VariantEntryID</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Box&gt;&gt;()</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character&gt;&gt;()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;VariantEntryID&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;VariantEntry&gt;&gt;()</td><td><a href="Core-Library-API#class-VariantEntry-compound">VariantEntry</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-VariantEntryIDManager-OBsingletonCB"><h2>class VariantEntryIDManager [singleton]</h2></a>

extends <a href="Collection-Library-API#class-IndexedSetDataType">IndexedSet&lt;&lt;VariantEntry&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>data</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[VariantEntry:Int]</a></td><td></td></tr>
<tr>
<td>lookup</td><td><a href="Collection-Library-API#class-VariantEntry">VariantEntry[]</a></td><td></td></tr>
</table>


# WeakReference.rogue
<a name="class-WeakReference"><h2>class WeakReference</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>operator?( ref:<a href="Core-Library-API#class-WeakReference">WeakReference</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native49</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>next_weak_reference</td><td><a href="Core-Library-API#class-WeakReference">WeakReference</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( _object:<a href="Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>object()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>set&#95;object( new_object:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-WeakReference">WeakReference</a></td><td></td></tr>
</table>


<a name="class-WeakReferenceOAOA$DataTypeCACA"><h2>class WeakReference<<$DataType>></h2></a>

extends <a href="Core-Library-API#class-WeakReference">WeakReference</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native49</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>next_weak_reference</td><td><a href="Core-Library-API#class-WeakReference">WeakReference</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>object()</td><td>$DataType</td><td></td></tr>
<tr>
<td>operator==( other_object:<a href="Core-Library-API#class-Object">Object</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# WorkList.rogue
<a name="class-WorkListOAOA$DataType-$CategoryCACA-OBsingletonCB"><h2>class WorkList<<$DataType,$Category>> [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Description
Multiple worklists can be used concurrently as long as they specify a different $Category as a template parameter. Example: <br><br>&nbsp;&nbsp;uses WorkList<br><br>&nbsp;&nbsp;use numbers = WorkList&lt;&lt;Int32&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;numbers.add( forEach in 1..10 )<br><br>&nbsp;&nbsp;&nbsp;&nbsp;use evens = WorkList&lt;&lt;Int32,Filtered&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;forEach (n in numbers)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (n % 2 == 0) evens.add( n )<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endForEach<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;@trace evens<br>&nbsp;&nbsp;&nbsp;&nbsp;endUse<br><br>&nbsp;&nbsp;endUse<br><br>A WorkList without an explicit category uses category 'Default'. 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>frame</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
current "frame" </td></tr>
<tr>
<td>sp_stack</td><td><a href="Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>stack</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
stack of previous content "frames" </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( list:<a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a> )</td><td></td><td></td></tr>
</table>


<a name="class-WorkListOAOA$DataTypeCACA-OBsingletonCB"><h2>class WorkList<<$DataType>> [singleton]</h2></a>

extends <a href="Core-Library-API#class-WorkListDataTypeCategory-singleton">WorkList&lt;&lt;$DataType,Default&gt;&gt;</a>


### Description
WorkList&lt;&lt;T&gt;&gt; provides an efficient alternative to allocating local lists of type T in frequent and/or recursive calls. <br><br>Internally WorkList uses only two lists: a current work list or "frame" and a "stack" list that saves content across recursive calls. The lists grow as new "high-level watermark" capacity is required but they are never freed. <br><br>Each time a WorkList&lt;&lt;T&gt;&gt; is 'use'd it saves any old work list contents, clears the list, and returns it as a new work list. On 'endUse' the current work list is cleared again and refilled with its previous contents. <br><br>EXAMPLE <br>&nbsp;&nbsp;method recurse&#95;in&#95;random&#95;directions<br>&nbsp;&nbsp;&nbsp;&nbsp;use dirs = WorkList&lt;&lt;Direction&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dirs.add( Direction.UP, Direction.LEFT, Direction.DOWN, Direction.RIGHT )<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;dirs.shuffle<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;forEach (dir in dirs) ...<br>&nbsp;&nbsp;&nbsp;&nbsp;endUse<br>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>frame</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
current "frame" </td></tr>
<tr>
<td>sp_stack</td><td><a href="Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>stack</td><td><a href="Collection-Library-API#class-ListDataType">List&lt;&lt;$DataType&gt;&gt;</a></td><td>
stack of previous content "frames" </td></tr>
</table>


# XorInt.rogue
<a name="class-XorInt-OBcompoundCB"><h2>class XorInt [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
XorInt stores an Int 'value' in two Int parts: 'x', arbitrarily taken from the system time, and 'a', which contains the encoding (value ~ x). <br><br>Methods such as value(), to-&gt;Int, and to-&gt;String return the original value, which is obtained with (a ~ x). <br><br>The purpose of XorInt is to store important game stats in such a way that memory scanners cannot find and modify e.g. gold and score. 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>create( a:<a href="Core-Library-API#class-Int-primitive">Int</a>, x:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator%( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator%( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator&amp;( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator&amp;( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator&#42;( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator&#42;( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator-( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator-( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator:&lt;&lt;:( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator:&lt;&lt;:( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;&gt;:( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;&gt;:( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator^( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator^( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator~( rhs:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>operator~( rhs:<a href="Core-Library-API#class-XorInt-compound">XorInt</a> )</td><td><a href="Core-Library-API#class-XorInt-compound">XorInt</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int&gt;&gt;()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;XorInt&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>value()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


