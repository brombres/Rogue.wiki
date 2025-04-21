# Averager.rogue
<a name="class-AveragerOAOA$DataTypeCACA-OBcompoundCB"><h2>class Averager<<$DataType>> [compound]</h2></a>

augments <a href="Standard/Math-Library-API#class-AveragerDataType-compound">Averager&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
Convenience class for calculating a numerical average. <br><br>EXAMPLE <br>&nbsp;&nbsp;uses Math/Averager<br><br>&nbsp;&nbsp;local avg = Averager&lt;&lt;Int32&gt;&gt;()<br>&nbsp;&nbsp;avg.add( 48 )<br>&nbsp;&nbsp;avg.add( 49 )<br>&nbsp;&nbsp;avg.add( 51 )<br>&nbsp;&nbsp;avg.add( 52 )<br>&nbsp;&nbsp;@trace avg.sum      # 200<br>&nbsp;&nbsp;@trace avg.count    # 4<br>&nbsp;&nbsp;@trace avg.average  # 50.0<br>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>sum</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( value:$DataType )</td><td></td><td></td></tr>
<tr>
<td>average()</td><td>$DataType</td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-AveragerDataType-compound">Averager&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Averager&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# AxisAngle.rogue
<a name="class-AxisAngle-OBcompoundCB"><h2>class AxisAngle [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( axis:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-AxisAngle-compound">AxisAngle</a></td><td></td></tr>
<tr>
<td>create( axis:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-AxisAngle-compound">AxisAngle</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>angle</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>axis</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-AxisAngle-compound">AxisAngle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;AxisAngle&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Best.rogue
<a name="class-BestOAOA$DataType-$ScoreTypeCACA-OBcompoundCB"><h2>class Best<<$DataType,$ScoreType>> [compound]</h2></a>

augments <a href="Standard/Math-Library-API#class-BestDataTypeScoreType-compound">Best&lt;&lt;$DataType,$ScoreType&gt;&gt;</a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
Tracks the best (value,score) pair among all considered pairs. <br><br>EXAMPLE <br>&nbsp;&nbsp;# Find the index of the smallest real number in a list.<br>&nbsp;&nbsp;uses Math/Best<br><br>&nbsp;&nbsp;local numbers = [3.1, 0.2, 5.8, -1.0, 4.0]<br><br>&nbsp;&nbsp;local best = Best&lt;&lt;Int32,Real&gt;&gt;( (a,b) =&gt; a &lt; b )<br>&nbsp;&nbsp;# The comparison function (a,b) should return true when score 'a' is better than score 'b'.<br><br>&nbsp;&nbsp;forEach (value at i in numbers)<br>&nbsp;&nbsp;&nbsp;&nbsp;best.consider( i, value )<br>&nbsp;&nbsp;endForEach<br><br>&nbsp;&nbsp;println "Lowest: numbers[$] = $" (best.value,best.score)<br>&nbsp;&nbsp;# Lowest: numbers[3] = -1.0<br>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( better_fn:Function($ScoreType,$ScoreType)-&gt;Logical )</td><td><a href="Standard/Math-Library-API#class-BestDataTypeScoreType-compound">Best&lt;&lt;$DataType,$ScoreType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>better_fn</td><td>Function($ScoreType,$ScoreType)-&gt;Logical</td><td></td></tr>
<tr>
<td>exists</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>score</td><td>$ScoreType</td><td></td></tr>
<tr>
<td>value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>consider( candidate_value:$DataType, candidate_score:$ScoreType )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns 'true' if a new best value is stored. </td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-BestDataTypeScoreType-compound">Best&lt;&lt;$DataType,$ScoreType&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Best&lt;&lt;$DataType,$ScoreType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-BestOAOA$DataTypeCACA-OBcompoundCB"><h2>class Best<<$DataType>> [compound]</h2></a>

augments <a href="Standard/Math-Library-API#class-BestDataType-compound">Best&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
Tracks the best value among all considered values. <br><br>EXAMPLE <br>&nbsp;&nbsp;# Find the smallest real number in a list.<br>&nbsp;&nbsp;uses Math/Best<br><br>&nbsp;&nbsp;local numbers = [3.1, 0.2, 5.8, -1.0, 4.0]<br><br>&nbsp;&nbsp;local best = Best&lt;&lt;Real&gt;&gt;( (a,b) =&gt; a &lt; b )<br><br>&nbsp;&nbsp;forEach (value in numbers)<br>&nbsp;&nbsp;&nbsp;&nbsp;best.consider( value )<br>&nbsp;&nbsp;endForEach<br><br>&nbsp;&nbsp;println "Lowest: $" (best.value)<br>&nbsp;&nbsp;# Lowest: numbers[3] = -1.0<br>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( better_fn:Function($DataType,$DataType)-&gt;Logical )</td><td><a href="Standard/Math-Library-API#class-BestDataType-compound">Best&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>better_fn</td><td>Function($DataType,$DataType)-&gt;Logical</td><td></td></tr>
<tr>
<td>exists</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>value</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>consider( candidate_value:$DataType )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns 'true' if a new best value is stored. </td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-BestDataType-compound">Best&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Logical&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Best&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# BigInt.rogue
<a name="class-BigInt"><h2>class BigInt</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>i64_limit</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>one</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>setup_complete</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ten</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>ten_e144</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>ten_e18</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>ten_e36</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>ten_e72</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>values</td><td><a href="Standard/Collection-Library-API#class-BigInt">BigInt[]</a></td><td></td></tr>
<tr>
<td>zero</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>create( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td>
Creates a BigInt object out of an Int64 value.  If 'n' is 0..15 then a pre-defined BigInt object will be returned instead. </td></tr>
<tr>
<td>init&#95;class()</td><td></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>data</td><td><a href="Standard/Collection-Library-API#class-Int32">Int32[]</a></td><td></td></tr>
<tr>
<td>sign_flag</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
1 or -1 </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( other:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td></td><td></td></tr>
<tr>
<td>init( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, new_object:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>init( value:<a href="Standard/Core-Library-API#class-String">String</a>, [base=10:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td>
Initializes this BigInt to a value specified as a string of digits in a given base.  'base' can be 2, 10, or 16. </td></tr>
<tr>
<td>bits()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>divide&#95;and&#95;mod( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigIntDivideAndModResult-compound">BigIntDivideAndModResult</a></td><td></td></tr>
<tr>
<td>divide&#95;and&#95;mod( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigIntDivideAndModResult-compound">BigIntDivideAndModResult</a></td><td></td></tr>
<tr>
<td>format( fmt:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
fmt <br>&nbsp;&nbsp;- #: right-justify in this many spaces; 0 fill if begins with 0<br>&nbsp;&nbsp;- ,: put comma separators<br></td></tr>
<tr>
<td>is&#95;negative()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;valid&#95;int32()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;valid&#95;int64()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;zero()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>normalized()</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td>
Removes excess zero values on the most signficant end and changes a negative zero to a positive zero. </td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator%( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator%( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator&amp;( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator&amp;( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator&#42;( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator&#42;( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator+( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator+( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator-( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator-( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator/( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator/( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator:&lt;&lt;:( bits:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;:( bits:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator:&gt;&gt;&gt;:( bits:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator^( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator^( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator|( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator|( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator~( n:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>operator~( n:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Returns -1, 0, or 1. </td></tr>
<tr>
<td>sqrt()</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int64&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( &binary, &hex )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( base:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-BigIntDivideAndModResult-OBcompoundCB"><h2>class BigIntDivideAndModResult [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( division:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a>, modulo:<a href="Standard/Math-Library-API#class-BigInt">BigInt</a> )</td><td><a href="Standard/Math-Library-API#class-BigIntDivideAndModResult-compound">BigIntDivideAndModResult</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>division</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
<tr>
<td>modulo</td><td><a href="Standard/Math-Library-API#class-BigInt">BigInt</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-BigIntDivideAndModResult-compound">BigIntDivideAndModResult</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;BigIntDivideAndModResult&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-BigPrimes-OBsingletonCB"><h2>class BigPrimes [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


# Degrees.rogue
<a name="class-Degrees-OBcompoundCB"><h2>class Degrees [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( degrees:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator?( degrees:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clamped( min:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a>, max:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>delta&#95;to( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td>
Returns the smallest number of degrees necessary to get from this angle to the specified other angle.  For example, Degrees(270).delta_to(Degrees(0)) yields Degrees(90), since turning 90 degrees will get you to 0 degrees "faster" than turning -270 degrees. </td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator%( degrees:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator&#42;( degrees:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator+( degrees:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator-( degrees:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator/( degrees:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other_value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other_value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator^( degrees:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>operator^( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Degrees&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Radians&gt;&gt;()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Math.rogue
<a name="class-Math"><h2>class Math</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


# Matrix.rogue
<a name="class-Matrix-OBcompoundCB"><h2>class Matrix [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>homogeneous_depth</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>left_handed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>create( r0c0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r1c0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r2c0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r3c0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r0c1:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r1c1:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r2c1:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r3c1:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r0c2:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r1c2:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r2c2:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r3c2:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r0c3:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r1c3:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r2c3:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, r3c3:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>decimal&#95;digit&#95;count( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>frustum( left:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, right:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, bottom:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, top:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z_near:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z_far:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [homogeneous_depth=Matrix.homogeneous_depth:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [left_handed=Matrix.left_handed:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>identity()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>look&#95;at( origin:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, target:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, [up=XYZ(0,-1,0):<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>], [left_handed=Matrix.left_handed:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>mode&#95;2dx( width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [depth_scale=1.0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [nominal_z=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Real?</a>], [perspective_center=XY(0.5,0.5):<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>], [invert_y=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [homogeneous_depth=Matrix.homogeneous_depth:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [left_handed=Matrix.left_handed:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>orthographic( left:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, right:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, bottom:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, top:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, near:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, far:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [offset=0.0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [homogeneous_depth=Matrix.homogeneous_depth:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [left_handed=Matrix.left_handed:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>perspective( fov_y:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a>, aspect_ratio:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z_near:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z_far:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [homogeneous_depth=Matrix.homogeneous_depth:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [left_handed=Matrix.left_handed:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate( degrees:<a href="Standard/Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate( radians:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate( theta:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a>, axis:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate&#95;x( theta:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate&#95;xy( radians:<a href="Standard/Geometry-Library-API#class-RadiansXY-compound">RadiansXY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate&#95;xyz( radians:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>rotate&#95;y( theta:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate&#95;z( theta:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>rotate&#95;zyx( radians:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>scale( k:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>scale( k:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, origin:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>scale( k:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>scale( k:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, origin:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>scale( k:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>scale( k:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, origin:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>shear( x_yz:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, y_xz:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, z_xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td>
x_yz: amount that x is sheared proportional to changes in y and z y_xz: amount that y is sheared proportional to changes in x and z z_xy: amount that z is sheared proportional to changes in x and y </td></tr>
<tr>
<td>shear( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>transform( position:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, internal_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, scale_z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [h_flip=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [v_flip=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td>
Returns a matrix encoding the following transformations in order of effect: <br>&nbsp;&nbsp;translate( (XY(0.5,0.5)-anchor.position) &#42; internal&#95;size )  # Put the anchor at (0,0)<br>&nbsp;&nbsp;scale( size / internal&#95;size )<br>&nbsp;&nbsp;if (h&#95;flip) scale&#95;x( -1 )<br>&nbsp;&nbsp;if (v&#95;flip) scale&#95;y( -1 )<br>&nbsp;&nbsp;translate( position )<br></td></tr>
<tr>
<td>transform( position:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, internal_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, scale_z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, rotation:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a>, [h_flip=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [v_flip=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td>
Returns a matrix encoding the following transformations in order of effect: <br>&nbsp;&nbsp;translate( -anchor.position &#42; internal&#95;size )  # Put anchor at origin<br>&nbsp;&nbsp;scale( size / internal&#95;size )<br>&nbsp;&nbsp;if (h&#95;flip) scale&#95;x( -1 )<br>&nbsp;&nbsp;if (v&#95;flip) scale&#95;y( -1 )<br>&nbsp;&nbsp;rotate( rotation )   # 3D rotation<br>&nbsp;&nbsp;translate( position )<br></td></tr>
<tr>
<td>transform( position:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, internal_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, scale_z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, rotation:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a>, [h_flip=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [v_flip=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td>
Returns a matrix encoding the following transformations in order of effect: <br>&nbsp;&nbsp;translate( (XY(0.5,0.5)-anchor.position) &#42; internal&#95;size )  # Put the anchor at (0,0)<br>&nbsp;&nbsp;scale( size / internal&#95;size )<br>&nbsp;&nbsp;if (h&#95;flip) scale&#95;x( -1 )<br>&nbsp;&nbsp;if (v&#95;flip) scale&#95;y( -1 )<br>&nbsp;&nbsp;rotate&#95;z( rotation )   # 2D rotation<br>&nbsp;&nbsp;translate( position )<br></td></tr>
<tr>
<td>translate( delta:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>translate( delta:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>viewport( left:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, top:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td>
Returns a matrix that converts coordinates from (left..&lt;left+width)x(top..&lt;top+height) -&gt; (-1..1,-1..1) </td></tr>
<tr>
<td>whole&#95;digit&#95;count( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>r0c0</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r0c1</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r0c2</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r0c3</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r1c0</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r1c1</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r1c2</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r1c3</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r2c0</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r2c1</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r2c2</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r2c3</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r3c0</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r3c1</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r3c2</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>r3c3</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>inverse&#95;transpose()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>inverted()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>operator&#42;( v:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator&#42;( v:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator&#42;( v:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>set( index:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Matrix32&gt;&gt;()</td><td><a href="Standard/Math-Library-API#class-Matrix32-compound">Matrix32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Matrix&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>transposed()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Matrix---OBcompoundCB"><h2>class Matrix32 [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( r0c0:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r1c0:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r2c0:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r3c0:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r0c1:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r1c1:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r2c1:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r3c1:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r0c2:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r1c2:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r2c2:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r3c2:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r0c3:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r1c3:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r2c3:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, r3c3:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix32-compound">Matrix32</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>r0c0</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r0c1</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r0c2</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r0c3</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r1c0</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r1c1</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r1c2</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r1c3</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r2c0</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r2c1</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r2c2</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r2c3</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r3c0</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r3c1</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r3c2</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>r3c3</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-Matrix32-compound">Matrix32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Matrix&gt;&gt;()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Matrix32&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# PerlinNoise.rogue
<a name="class-PerlinNoise-OBsingletonCB"><h2>class PerlinNoise [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>default_permutation_values</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>permutation_table</td><td><a href="Standard/Collection-Library-API#class-Int">Int[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>generate( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [frequency=8.0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [output=Real[]:<a href="Standard/Collection-Library-API#class-Real">Real[]</a>] )</td><td><a href="Standard/Collection-Library-API#class-Real">Real[]</a></td><td>
Generates a width×height list of 2D Perlin noise values, each -1..1. <br><br>frequency <br>&nbsp;&nbsp;How “zoomed” the noise is; increase for larger features.<br></td></tr>
<tr>
<td>randomize( [random=Random:<a href="Standard/Math-Library-API#class-Random-singleton">Random</a>] )</td><td></td><td></td></tr>
<tr>
<td>use&#95;default&#95;settings()</td><td></td><td></td></tr>
</table>


# Quaternion.rogue
<a name="class-Quaternion-OBcompoundCB"><h2>class Quaternion [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
Adapted from the Iirlicht Quaternion by Nikolaus Gebhardt 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [x=0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [y=0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [z=0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>], [w=1.0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>create( aa:<a href="Standard/Math-Library-API#class-AxisAngle-compound">AxisAngle</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>create( from:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, to:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>create( m:<a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>create( rotation:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>identity()</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>w</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>z</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>dot( other:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>inverted()</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>is&#95;identity()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>linear&#95;tween( target:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a>, t:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>matches( other:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a>, tolerance:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>normalized()</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>operator&#42;( n:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>operator&#42;( v:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>operator/( n:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>rotated( by_angles:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;AxisAngle&gt;&gt;()</td><td><a href="Standard/Math-Library-API#class-AxisAngle-compound">AxisAngle</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Matrix&gt;&gt;()</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Quaternion&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;RadiansXYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Matrix&gt;&gt;( handle:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, translate:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Math-Library-API#class-Matrix-compound">Matrix</a></td><td></td></tr>
<tr>
<td>tween( target:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a>, t:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [threshold=0.05:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Radians.rogue
<a name="class-Radians-OBcompoundCB"><h2>class Radians [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( degrees:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator?( radians:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clamped( min:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a>, max:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>cos()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>delta&#95;to( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td>
Returns the smallest number of radians necessary to get from this angle to the specified other angle.  For example, Radians(pi*3/2).delta_to(Radians(0)) yields Radians(pi/2), since turning pi/2 radians will get you to 0 radians "faster" than turning -pi*3/2 radians. </td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator%( radians:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator&#42;( radians:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator+( radians:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator-( radians:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator/( radians:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other_value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other_value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator^( other:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>operator^( radians:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>sin()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>tan()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Degrees&gt;&gt;()</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Radians&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Real&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Random.rogue
<a name="class-Random-OBsingletonCB"><h2>class Random [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
This random number generator produces evenly distributed pseudo-random values. <br><br>You may create a Random object with a 'seed' value; generators created with the same seed always return the same sequence of random numbers. If a seed is not specified then the current System.time_ms is used. <br><br>Under the hood Random uses the PCG32 algorithm adapted from: https://github.com/imneme/pcg-c-basic 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>seed</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td>
The original state value. </td></tr>
<tr>
<td>state</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td>
The current state used to produce the next psuedo-random number. </td></tr>
<tr>
<td>stream</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td>
A PCG32-specific modifier that essentially acts as an additional seed. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/Math-Library-API#class-Random-singleton">Random</a> )</td><td></td><td>
Constructs this Random generator to be a duplicate of an existing Random generator. They will produce identical results given identical calls. </td></tr>
<tr>
<td>init( seed:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, [stream=0x14057b7ef767814f:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>] )</td><td></td><td>
Constructs a Random generator with the specified seed and optional stream parameter. 'stream' defaults to 0x14057b7e_f767814f. If you pass an explicit value, note that the canonical PCG algorithm performs 'stream = (stream :&lt;&lt;: 1) | 1' but this implementation only performs 'stream | 1'. This ensures that 'stream' isn't modified each time it is passed from one Random generator to another. </td></tr>
<tr>
<td>byte()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Returns a random byte between 0 and 255. </td></tr>
<tr>
<td>chance( p:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Has a proportional chance 'p' to return true (0 &lt; p &lt; 1.0). Example: <br>&nbsp;&nbsp;Random.chance(0.75)  # returns true 75% of the time statistically speaking.<br></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Math-Library-API#class-Random-singleton">Random</a></td><td>
Returns a duplicate Random generator. Given identical calls, it will produce identical results to this Random generator. </td></tr>
<tr>
<td>color()</td><td><a href="Standard/Graphics-Library-API#class-Color-compound">Color</a></td><td>
Returns a color with randomized (r,g,b) values and an alpha of 1.0. </td></tr>
<tr>
<td>degrees()</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>gaussian()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns a random number from a normal distribution of avg=0, stddev=1 68.2% chance of being between -1..1 95.45% chance of being between -2..2 99.73% chance of being -3..3 99.994% chance of being -4..4 Real number precision limits the results to [-8.5,8.5] From: https://stackoverflow.com/a/218600/135791 </td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>int()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>int32()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Returns a normalized, evenly distributed random integer in the range [0,2^31-1] inclusive. </td></tr>
<tr>
<td>int64()</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Returns a normalized, evenly distributed random integer in the range [0,2^63-1] inclusive. </td></tr>
<tr>
<td>int( limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Returns an evenly distributed random integer in the range [0,limit) - includes 0 but does not include limit. <br><br>int(limit) is preferred over int % limit because it avoids the low number bias of a simple lib. <br><br>Example: <br>&nbsp;&nbsp;println( Random.int(100) )  # Prints a number 0..99<br></td></tr>
<tr>
<td>int( low:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, high:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Returns a random integer between low and high, inclusive. </td></tr>
<tr>
<td>int32( limit:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Returns an evenly distributed random integer in the range [0,limit) - includes 0 but does not include limit. <br><br>int32(limit) is preferred over int32 % limit because it avoids the low number bias of a simple lib. <br><br>Example: <br>&nbsp;&nbsp;println( Random.int32(100) )  # Prints a number 0..99<br></td></tr>
<tr>
<td>int32( low:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a>, high:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Returns a random integer between low and high, inclusive. </td></tr>
<tr>
<td>int&#95;xy( limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>int&#95;xy( limit:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>logical()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns either "true" or "false" with equal likelihood. </td></tr>
<tr>
<td>next32()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Returns an pseudo-random Int32 in the full range of possible values [-80000000,7FFFffff]. </td></tr>
<tr>
<td>radians()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>real()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns a random number 0 &lt; n &lt; 1.0 </td></tr>
<tr>
<td>real32()</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Returns a random number 0 &lt; n &lt; 1.0 </td></tr>
<tr>
<td>real64()</td><td><a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Returns a random number 0 &lt; n &lt; 1.0 </td></tr>
<tr>
<td>real( limit:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns a random number 0 &lt; n &lt; limit </td></tr>
<tr>
<td>real( low:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, high:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Returns a random number low &lt; n &lt; high </td></tr>
<tr>
<td>real32( limit:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Returns a random number 0 &lt; n &lt; limit </td></tr>
<tr>
<td>real32( low:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, high:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td>
Returns a random number low &lt; n &lt; high </td></tr>
<tr>
<td>real64( limit:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Returns a random number 0 &lt; n &lt; limit </td></tr>
<tr>
<td>real64( low:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, high:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a></td><td>
Returns a random number low &lt; n &lt; high </td></tr>
<tr>
<td>reset( seed:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>, [stream=0x14057b7ef767814f:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>] )</td><td></td><td>
Resets the Random generator to use the specified seed and optional stream parameter. 'stream' defaults to 0x14057b7e_f767814f. If you pass an explicit value, note that the canonical PCG algorithm performs 'stream = (stream :&lt;&lt;: 1) | 1' but this implementation only performs 'stream | 1'. This ensures that 'stream' isn't modified each time it is passed from one Random generator to another. </td></tr>
<tr>
<td>xy()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xy( limit:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xy( limit:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xyz()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td>
Creates a XYZ compound with randomized (x,y,z) values, each in the range (0.0,1.0) exclusive. </td></tr>
<tr>
<td>xyz( low:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, high:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td>
Returns a XYZ compound with an evenly distributed random real number in the range (low,high) exclusive (does not include low or high). for each of the (x,y,z) values. </td></tr>
<tr>
<td>xyzw()</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td>
Creates a XYZW compound with randomized (x,y,z,w) values, each in the range (0.0,1.0) exclusive. </td></tr>
<tr>
<td>xyzw( low:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, high:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td>
Returns a XYZW compound with an evenly distributed random real number in the range (low,high) exclusive (does not include low or high). for each of the (x,y,z,w) values. </td></tr>
</table>


