# Anchor.rogue
<a name="class-Anchor-OBcompoundCB"><h2>class Anchor [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>operator&#42;( anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
anchor * size -&gt; delta (or the anchor position within the area (0,0,size)) Anchor.TOP_LEFT     * Display.size -&gt; XY(0,0) Anchor.BOTTOM_RIGHT * Display.size -&gt; Display.size </td></tr>
<tr>
<td>operator&#42;( size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
size * anchor -&gt; delta (or the anchor position within the area (0,0,size)) Display.size * Anchor.TOP_LEFT     -&gt; XY(0,0) Display.size * Anchor.BOTTOM_RIGHT -&gt; Display.size </td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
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
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Anchor&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Box.rogue
<a name="class-Box-OBcompoundCB"><h2>class Box [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( corners:<a href="Standard/Geometry-Library-API#class-Corners-compound">Corners</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>create( existing:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td>
Copy constructor. Boxes are immutable so this just returns the same box, but provided to ensure that Box(B) == B. </td></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>create( size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>create( width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>from&#95;corners( top_left:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, bottom_right:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>at( anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>at( proportional_position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>at( u:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, v:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>at&#95;random( [gen=Random:<a href="Standard/Math-Library-API#class-Random-singleton">Random</a>] )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>bottom()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>bottom&#95;left()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>bottom&#95;right()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>bottommost( height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>cell( grid_index:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, grid_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td>
Example: <br>&nbsp;&nbsp;cell( XY(i,j), XY(3,3) ) returns the bounds of one of the following grid cells<br>&nbsp;&nbsp;depending on the values of (i,j):<br><br>&nbsp;&nbsp;(0,0) | (1,0) | (2,0)<br>&nbsp;&nbsp;------+-------+------<br>&nbsp;&nbsp;(0,1) | (1,1) | (2,1)<br>&nbsp;&nbsp;------+-------+------<br>&nbsp;&nbsp;(0,2) | (1,2) | (2,2)<br></td></tr>
<tr>
<td>center()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>clamped( enclosing:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, &shrink_to_fit )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td>
Clamps this box to the enclosing box </td></tr>
<tr>
<td>containing( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>contains( other:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( pos:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>cropped( delta:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>cropped( left:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, top:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, right:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, bottom:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>expanded( delta:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>expanded( left:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, top:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, right:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, bottom:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>intersection( rhs:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a></td><td>
Returns the intersection of this box with another box. </td></tr>
<tr>
<td>intersects( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>left()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>leftmost( width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator&amp;( rhs:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator+( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator-( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td>
Returns the union of this box with another box. </td></tr>
<tr>
<td>positioned&#95;within( enclosing:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>relative&#95;to( anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td>
Returns box of this.size that is positioned relative to its original position as an origin. <br><br>For example, if XY(640,480) is the center of the screen, then: - Box(640,480,100,100) places the top-left corner of the box on (640,480) - Box(640,480,100,100).relative_to(Anchor.CENTER) places the center of the box on (640,480) - Box(640,480,100,100).relative_to(Anchor.BOTTOM_RIGHT) places the bottom-right corner of the box on (640,480) </td></tr>
<tr>
<td>right()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>rightmost( width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>subset( subset_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>subset&#95;x( new_width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>subset&#95;y( new_height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Circle&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Box&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Quad&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>top()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>top&#95;left()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>top&#95;right()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>topmost( height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>width()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>with&#95;height( new_height:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>with&#95;position( new_position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>with&#95;size( new_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>with&#95;width( new_width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>x()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>x1()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>x2()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>y()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>y1()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>y2()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


# Circle.rogue
<a name="class-Circle-OBcompoundCB"><h2>class Circle [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, radius:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>radius</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>at( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the point along the edge of the circle at the given angle. <br><br>Example: <br>&nbsp;&nbsp;one&#95;oclock = circle.at( Degrees(360.0/12.0) )<br></td></tr>
<tr>
<td>at( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the point along the edge of the circle at the given angle. <br><br>Example: <br>&nbsp;&nbsp;one&#95;oclock = circle.at( 2&#42;Radians(pi/12) )<br></td></tr>
<tr>
<td>bounding&#95;box()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>contains( point:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intersects( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>operator+( delta:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>operator-( delta:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Circle&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Corners.rogue
<a name="class-Corners-OBcompoundCB"><h2>class Corners [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Geometry-Library-API#class-Corners-compound">Corners</a></td><td></td></tr>
<tr>
<td>create( top_left:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, bottom_right:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Corners-compound">Corners</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bottom_right</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>top_left</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>at( p:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Corners-compound">Corners</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Box&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Corners&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Ellipse.rogue
<a name="class-Ellipse-OBcompoundCB"><h2>class Ellipse [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ellipse-compound">Ellipse</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Ellipse-compound">Ellipse</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Ellipse&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# IntBox.rogue
<a name="class-IntBox-OBcompoundCB"><h2>class IntBox [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( corners:<a href="Standard/Geometry-Library-API#class-IntCorners-compound">IntCorners</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>create( existing:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td>
Copy constructor. Boxes are immutable so this just returns the same box, but provided to ensure that IntBox(B) == B. </td></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, size:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>create( size:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>create( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, size:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>from&#95;corners( top_left:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, bottom_right:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>at( anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>at( proportional_position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>at( u:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, v:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>at&#95;random( [gen=Random:<a href="Standard/Math-Library-API#class-Random-singleton">Random</a>] )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>bottom()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bottom&#95;left()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>bottom&#95;right()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>bottommost( height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>cell( grid_index:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, grid_size:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td>
Example: <br>&nbsp;&nbsp;at( IntXY(i,j), IntXY(3,3) ) returns the bounds of one of the following grid cells:<br><br>&nbsp;&nbsp;(0,0) | (1,0) | (2,0)<br>&nbsp;&nbsp;------+-------+------<br>&nbsp;&nbsp;(0,1) | (1,1) | (2,1)<br>&nbsp;&nbsp;------+-------+------<br>&nbsp;&nbsp;(0,2) | (1,2) | (2,2)<br></td></tr>
<tr>
<td>center()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>clamped( enclosing:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a>, &shrink_to_fit )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td>
Clamps this box to the enclosing box </td></tr>
<tr>
<td>contains( other:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( pos:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>cropped( delta:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>cropped( left:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>expanded( delta:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>expanded( left:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intersection( rhs:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">IntBox?</a></td><td>
Returns the intersection of this box with another box. </td></tr>
<tr>
<td>intersects( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>left()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>leftmost( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator&amp;( rhs:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator+( offset:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator-( offset:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td>
Returns the union of this box with another box. </td></tr>
<tr>
<td>positioned&#95;within( enclosing:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>relative&#95;to( anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td>
Returns box of this.size that is positioned relative to its original position as an origin. <br><br>For example, if IntXY(640,480) is the center of the screen, then: - IntBox(640,480,100,100) places the top-left corner of the box on (640,480) - IntBox(640,480,100,100).relative_to(Anchor.CENTER) places the center of the box on (640,480) - IntBox(640,480,100,100).relative_to(Anchor.BOTTOM_RIGHT) places the bottom-right corner of the box on (640,480) </td></tr>
<tr>
<td>right()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>rightmost( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>subset( subset_size:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>subset&#95;x( new_width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>subset&#95;y( new_height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Box&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;IntBox&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Quad&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>top()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>top&#95;left()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>top&#95;right()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>topmost( height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>width()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>with&#95;height( new_height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>with&#95;position( new_position:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>with&#95;size( new_size:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>with&#95;width( new_width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>x()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x1()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x2()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y1()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y2()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


# IntCorners.rogue
<a name="class-IntCorners-OBcompoundCB"><h2>class IntCorners [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( bounds:<a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntCorners-compound">IntCorners</a></td><td></td></tr>
<tr>
<td>create( top_left:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, bottom_right:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntCorners-compound">IntCorners</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bottom_right</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>top_left</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-IntCorners-compound">IntCorners</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;IntBox&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;IntCorners&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# IntXY.rogue
<a name="class-IntXY-OBcompoundCB"><h2>class IntXY [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>create( real_xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&amp;( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator&amp;( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator+( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator+( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator-( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator-( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator^( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator^( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator|( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator|( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator~( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator~( a:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, b:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>clamped( low:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a>, high:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>clamped&#95;high( limit:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( limit:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>cross( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>degrees()</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>distance&#95;to( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>dot( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;zero()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>magnitude()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>magnitude&#95;squared()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>max()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>max( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns an IntXY containing the max X and the max Y of 'this' and 'other'. </td></tr>
<tr>
<td>min()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>min( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns an IntXY containing the min X and the min Y of 'this' and 'other'. </td></tr>
<tr>
<td>normal()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns the normal of this vector. </td></tr>
<tr>
<td>normalized()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns the largest X and the largest Y between this value and the other value. </td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns the smaller X and the smaller Y between this value and the other value. </td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>product()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>radians()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>sign()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>sum()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;IntXY&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>xv()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>yv()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>yx()</td><td><a href="Standard/Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
</table>


# Line.rogue
<a name="class-Line-OBcompoundCB"><h2>class Line [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>create( ax:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, ay:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, bx:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, by:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>b</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>at( p:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>bounding&#95;box()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>direction()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intersection( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Line?</a></td><td>
https://math.stackexchange.com/questions/311921/get-location-of-vector-circle-intersection </td></tr>
<tr>
<td>intersection( other:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a>, &clamp=true )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td>
Returns the point of intersection between this line and another line. </td></tr>
<tr>
<td>intersects( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>normal()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&amp;( other:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>operator+( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>operator-( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>reversed()</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Line&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Ray&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-LineOAOA$DataTypeCACA-OBcompoundCB"><h2>class Line<<$DataType>> [compound]</h2></a>

augments <a href="Standard/Geometry-Library-API#class-LineDataType-compound">Line&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:$DataType, b:$DataType )</td><td><a href="Standard/Geometry-Library-API#class-LineDataType-compound">Line&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td>$DataType</td><td></td></tr>
<tr>
<td>b</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-LineDataType-compound">Line&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Line&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# LineGenerator.rogue
<a name="class-LineGenerator-OBcompoundCB"><h2>class LineGenerator [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-LineGenerator-compound">LineGenerator</a></td><td></td></tr>
<tr>
<td>create( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Geometry-Library-API#class-LineGenerator-compound">LineGenerator</a></td><td></td></tr>
<tr>
<td>create( x1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, x2:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, step_x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, x_error:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y2:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, step_y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y_error:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, error:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, is_horizontal:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>, has_another:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Standard/Geometry-Library-API#class-LineGenerator-compound">LineGenerator</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>has_another</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_horizontal</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>step_x</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>step_y</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x1</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x2</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>x_error</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y1</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y2</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y_error</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>advance()</td><td></td><td></td></tr>
<tr>
<td>advance&#95;x()</td><td></td><td></td></tr>
<tr>
<td>advance&#95;y()</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;finished()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-LineGenerator-compound">LineGenerator</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>steps&#95;remaining()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;LineGenerator&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>width()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


# Quad.rogue
<a name="class-Quad-OBcompoundCB"><h2>class Quad [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>create( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, c:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, d:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>create( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>b</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>c</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>d</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>at( p:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>bounds()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>centroid()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>contains( point:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intersects( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this Quad quad and `line` intersect. </td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>operator+( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>operator-( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Box&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Quad&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-Quad---OBcompoundCB"><h2>class Quad32 [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:<a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a>, b:<a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a>, c:<a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a>, d:<a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad32-compound">Quad32</a></td><td></td></tr>
<tr>
<td>create( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Geometry-Library-API#class-Quad32-compound">Quad32</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a></td><td></td></tr>
<tr>
<td>b</td><td><a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a></td><td></td></tr>
<tr>
<td>c</td><td><a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a></td><td></td></tr>
<tr>
<td>d</td><td><a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-Quad32-compound">Quad32</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Quad32-compound">Quad32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Quad32&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Quad&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-QuadOAOA$DataTypeCACA-OBcompoundCB"><h2>class Quad<<$DataType>> [compound]</h2></a>

augments <a href="Standard/Geometry-Library-API#class-QuadDataType-compound">Quad&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:$DataType, b:$DataType, c:$DataType, d:$DataType )</td><td><a href="Standard/Geometry-Library-API#class-QuadDataType-compound">Quad&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td>$DataType</td><td></td></tr>
<tr>
<td>b</td><td>$DataType</td><td></td></tr>
<tr>
<td>c</td><td>$DataType</td><td></td></tr>
<tr>
<td>d</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-QuadDataType-compound">Quad&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Quad&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Ray.rogue
<a name="class-Ray-OBcompoundCB"><h2>class Ray [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>create( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, direction:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>direction</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intersection( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>intersection( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td>
https://math.stackexchange.com/questions/311921/get-location-of-vector-circle-intersection </td></tr>
<tr>
<td>intersection( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>intersection( other:<a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>intersection( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>intersection( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>intersects( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator+( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>operator-( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>reflected( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>reflected( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>reflected( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>reflected( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>reflected( triangle:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Line&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td>
Returns a Line with this ray's position as the first endpoint with the second endpoint an arbitrary 10,000 units away. </td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Ray&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Line&gt;&gt;( length:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Standard/Geometry-Library-API#class-Line-compound">Line</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Triangle.rogue
<a name="class-Triangle-OBcompoundCB"><h2>class Triangle [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
[a,b,c] should be defined in clockwise order to ensure visibility 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, c:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>b</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>c</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bounding&#95;box()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>centroid()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>contains( point:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Using Barycentric technique as described here: <br>&nbsp;&nbsp;http://www.blackpawn.com/texts/pointinpoly/default.html<br></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intersects( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( circle:<a href="Standard/Geometry-Library-API#class-Circle-compound">Circle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( other:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>intersects( quad:<a href="Standard/Geometry-Library-API#class-Quad-compound">Quad</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>operator&#42;( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>operator+( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>operator-( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>operator/( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-Triangle-compound">Triangle</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Triangle&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-TriangleOAOA$DataTypeCACA-OBcompoundCB"><h2>class Triangle<<$DataType>> [compound]</h2></a>

augments <a href="Standard/Geometry-Library-API#class-TriangleDataType-compound">Triangle&lt;&lt;$DataType&gt;&gt;</a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
[a,b,c] should be defined in clockwise order to ensure visibility 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:$DataType, b:$DataType, c:$DataType )</td><td><a href="Standard/Geometry-Library-API#class-TriangleDataType-compound">Triangle&lt;&lt;$DataType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td>$DataType</td><td></td></tr>
<tr>
<td>b</td><td>$DataType</td><td></td></tr>
<tr>
<td>c</td><td>$DataType</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-TriangleDataType-compound">Triangle&lt;&lt;$DataType&gt;&gt;</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Triangle&lt;&lt;$DataType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# XY.rogue
<a name="class-DegreesXY-OBcompoundCB"><h2>class DegreesXY [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-DegreesXY-compound">DegreesXY</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-DegreesXY-compound">DegreesXY</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-DegreesXY-compound">DegreesXY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;DegreesXY&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;RadiansXY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-RadiansXY-compound">RadiansXY</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RadiansXY-OBcompoundCB"><h2>class RadiansXY [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-RadiansXY-compound">RadiansXY</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-RadiansXY-compound">RadiansXY</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-RadiansXY-compound">RadiansXY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;DegreesXY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-DegreesXY-compound">DegreesXY</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RadiansXY&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-XY-OBcompoundCB"><h2>class XY [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( n:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>create( v:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator%( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator&#42;( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator+( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator-( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator/( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator^( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator^( a:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, b:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>bounding&#95;box()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>ceiling()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>clamped( box:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Adjusts this point to be within the boundaries of the given box. </td></tr>
<tr>
<td>clamped( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the point along the given line segment that is closest to this point. <br><br>Notes: <br><br>Points along the line are defined by: <br><br>&nbsp;&nbsp;Line(t) = line.a + t &#42; (line.b - line.a)<br><br>where t is 0 to 1.  We can define t as: <br><br>&nbsp;&nbsp;A = v - line.a<br>&nbsp;&nbsp;B = line.b - line.a<br>&nbsp;&nbsp;t = dot(A,B) / dot(B,B)<br><br>as this is the projection of A along and proportional to B. </td></tr>
<tr>
<td>clamped( low:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, high:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>clamped( ray:<a href="Standard/Geometry-Library-API#class-Ray-compound">Ray</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the point along the given ray that is closest to this point. <br><br>Notes: <br><br>Points along the ray are defined by: <br><br>&nbsp;&nbsp;Ray(t) = ray.position + t &#42; ray.direction<br><br>where t is 0 or higher.  We can define t as: <br><br>&nbsp;&nbsp;A = pt - line.position<br>&nbsp;&nbsp;B = line.direction<br>&nbsp;&nbsp;t = dot(A,B) / dot(B,B)<br><br>as this is the projection of A along and proportional to B. </td></tr>
<tr>
<td>clamped&#95;high( limit:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>clamped&#95;low( limit:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>cross( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>degrees()</td><td><a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>distance&#95;to( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>dot( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>floor()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;zero()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>magnitude()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>magnitude&#95;squared()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>max()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>max( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns an XY containing the max X and the max Y of 'this' and 'other'. </td></tr>
<tr>
<td>min()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>min( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns an XY containing the min X and the min Y of 'this' and 'other'. </td></tr>
<tr>
<td>normal()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the normal of this vector. </td></tr>
<tr>
<td>normalized()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>or&#95;larger( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the largest X and the largest Y between this value and the other value. </td></tr>
<tr>
<td>or&#95;smaller( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the smaller X and the smaller Y between this value and the other value. </td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>product()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>radians()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>reflected( surface_normal:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>rotated( angle:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>side( line:<a href="Standard/Geometry-Library-API#class-Line-compound">Line</a> )</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Returns 0 if on the line, 1 if on the same side as line.normal points out of, and -1 if on the opposite side </td></tr>
<tr>
<td>sign()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>sum()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;XY&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>xv()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>yv()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>yx()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-XY---OBcompoundCB"><h2>class XY32 [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, y:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a></td><td></td></tr>
<tr>
<td>create( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-XY32-compound">XY32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;XY32&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# XYZ.rogue
<a name="class-DegreesXYZ-OBcompoundCB"><h2>class DegreesXYZ [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;DegreesXYZ&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;RadiansXYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-RadiansXYZ-OBcompoundCB"><h2>class RadiansXYZ [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;DegreesXYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RadiansXYZ&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-XYZ-OBcompoundCB"><h2>class XYZ [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [z=0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>create( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>create( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>zero()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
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
<td>cross( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>dot( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>magnitude()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>magnitude&#95;squared()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>normalized()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator%( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator&#42;( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator+( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator-( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator/( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator^( other:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>operator^( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;XYZ&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>xy()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xz()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>yz()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-XYZ---OBcompoundCB"><h2>class XYZ32 [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, y:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a>, z:<a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ32-compound">XYZ32</a></td><td></td></tr>
<tr>
<td>create( xyz:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZ32-compound">XYZ32</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
<tr>
<td>z</td><td><a href="Standard/Core-Library-API#class-Real32-primitive">Real32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-XYZ32-compound">XYZ32</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;XYZ32&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# XYZW.rogue
<a name="class-XYZW-OBcompoundCB"><h2>class XYZW [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create()</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>create( x:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, y:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [w=1:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>create( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>create( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>create( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, z:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, w:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>create( xyz:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>create( xyz:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a>, w:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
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
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator-()</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator%( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator%( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator&#42;( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator+( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator-( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator/( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator^( other:<a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>operator^( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Color&gt;&gt;()</td><td><a href="Standard/Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;XYZW&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZ&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>xy()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>xyz()</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
</table>


