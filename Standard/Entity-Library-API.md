# Attributes.rogue
<a name="enum-Attributes-OBbitflagsCB"><h2>enum Attributes [bitflags]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>HIDDEN</td><td>1</td><td></td></tr>
<tr>
<td>INPUT_DISABLED</td><td>2</td><td></td></tr>
<tr>
<td>MODIFIED</td><td>4</td><td></td></tr>
<tr>
<td>FOREGROUND</td><td>8</td><td></td></tr>
<tr>
<td>STARTED</td><td>16</td><td></td></tr>
<tr>
<td>H_FLIP</td><td>32</td><td></td></tr>
<tr>
<td>V_FLIP</td><td>64</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ListDataType">Attributes[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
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
<td>foreground()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>h&#95;flip()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>hidden()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>input&#95;disabled()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>modified()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&amp;( flag:<a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a> )</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( flag:<a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a> )</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;foreground( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;h&#95;flip( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;hidden( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;input&#95;disabled( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;modified( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;started( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;v&#95;flip( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>started()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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
<tr>
<td>v&#95;flip()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# Entity.rogue
<a name="class-Entity"><h2>class Entity</h2></a>

extends <a href="Standard/Collection-Library-API#class-NodeExtendedNodeType">Node&lt;&lt;Entity&gt;&gt;</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next_id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/Entity-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>init( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>attach&#95;script( new_script:<a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
<tr>
<td>change&#95;script( new_script:<a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>draw( &fg )</td><td></td><td></td></tr>
<tr>
<td>h&#95;flip()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>is&#95;visible()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw&#95;fg()</td><td></td><td></td></tr>
<tr>
<td>on&#95;start()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>properties()</td><td><a href="Standard/Entity-Library-API#class-Properties-compound">Properties</a></td><td></td></tr>
<tr>
<td>set&#95;h&#95;flip( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;visible( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;v&#95;flip( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>start()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>v&#95;flip()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# Entity2D.rogue
<a name="class-Entity-D"><h2>class Entity2D</h2></a>

extends <a href="Standard/Entity-Library-API#class-Entity">Entity</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>nominal_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>rotation</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>scale</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>scale_z</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>z</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/Entity-Library-API#class-Entity2D">Entity2D</a> )</td><td></td><td></td></tr>
<tr>
<td>init( nominal_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, [script=null:<a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( script:<a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;bottom()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;bottom&#95;left()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;bottom&#95;right()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;center()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;left()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;right()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;top()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;top&#95;left()</td><td></td><td></td></tr>
<tr>
<td>anchor&#95;top&#95;right()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Entity-Library-API#class-Entity2D">Entity2D</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>reset&#95;size( nominal_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, [scale=XY(1.0):<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>] )</td><td></td><td></td></tr>
<tr>
<td>rotation&#95;x()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>rotation&#95;y()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>rotation&#95;z()</td><td><a href="Standard/Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;fill( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;fit( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( degrees:<a href="Standard/Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( radians:<a href="Standard/Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( rotation:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation&#95;x( radians:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation&#95;y( radians:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation&#95;z( radians:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( nominal_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, scale:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# Entity3D.rogue
<a name="class-Entity-D"><h2>class Entity3D</h2></a>

extends <a href="Standard/Entity-Library-API#class-Entity">Entity</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>rotation</td><td><a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>scale</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Entity-Library-API#class-Entity3D">Entity3D</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;position( pos:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;position( position:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( rotation:<a href="Standard/Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( z:<a href="Standard/Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( s:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( size:<a href="Standard/Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( sz:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


# EntityScript.rogue
<a name="class-Entity-DScript"><h2>class Entity2DScript</h2></a>

extends <a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>entity</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( entity:<a href="Standard/Entity-Library-API#class-Entity2D">Entity2D</a> )</td><td></td><td></td></tr>
<tr>
<td>entity()</td><td><a href="Standard/Entity-Library-API#class-Entity2D">Entity2D</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>set&#95;position( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-EntityScript"><h2>class EntityScript</h2></a>

extends <a href="Standard/Control-Library-API#class-StateExtendedTypechange_stateexit_state">State&lt;&lt;EntityScript,change_script,exit_script&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
time since last update </td></tr>
<tr>
<td>duration</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>entity</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>next_state</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>prev_time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
0 = not started </td></tr>
<tr>
<td>t</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( entity:<a href="Standard/Entity-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>entity()</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw&#95;fg()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>properties()</td><td><a href="Standard/Entity-Library-API#class-Properties-compound">Properties</a></td><td></td></tr>
</table>


# Properties.rogue
<a name="class-Properties-OBcompoundCB"><h2>class Properties [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( entity:<a href="Standard/Entity-Library-API#class-Entity">Entity</a> )</td><td><a href="Standard/Entity-Library-API#class-Properties-compound">Properties</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>entity</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Entity-Library-API#class-Properties-compound">Properties</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>set( name:<a href="Standard/Core-Library-API#class-String">String</a>, value:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Properties&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


