# Attributes.rogue
<a name="enum-Attributes-OBbitflagsCB"><h2>enum Attributes [bitflags]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>ACTIVE</td><td>1</td><td></td></tr>
<tr>
<td>INVISIBLE</td><td>2</td><td></td></tr>
<tr>
<td>INTANGIBLE</td><td>4</td><td></td></tr>
<tr>
<td>POINTER_PASSTHROUGH</td><td>8</td><td></td></tr>
<tr>
<td>MODIFIED</td><td>16</td><td></td></tr>
<tr>
<td>FOREGROUND</td><td>32</td><td></td></tr>
<tr>
<td>STARTED</td><td>64</td><td></td></tr>
<tr>
<td>H_FLIP</td><td>128</td><td></td></tr>
<tr>
<td>V_FLIP</td><td>256</td><td></td></tr>
<tr>
<td>MANUALLY_UPDATE_CONTENT_LAYOUT</td><td>512</td><td></td></tr>
<tr>
<td>CLIP</td><td>1024</td><td></td></tr>
<tr>
<td>CONSTANT_WIDTH</td><td>2048</td><td></td></tr>
<tr>
<td>CONSTANT_HEIGHT</td><td>4096</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-ListDataType">Attributes[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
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
<td>active()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>clip()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>constant&#95;height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>constant&#95;size()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>constant&#95;width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>foreground()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>h&#95;flip()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>intangible()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>invisible()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>manually&#95;update&#95;content&#95;layout()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>modified()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&amp;( flag:<a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a> )</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( flag:<a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a> )</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>pointer&#95;passthrough()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;active( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;constant&#95;height( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;constant&#95;size( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;constant&#95;width( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;foreground( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;h&#95;flip( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;intangible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;invisible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;manually&#95;update&#95;content&#95;layout( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;modified( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;pointer&#95;passthrough( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;started( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;v&#95;flip( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>started()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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
<tr>
<td>v&#95;flip()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# Entity.rogue
<a name="class-Entity"><h2>class Entity</h2></a>

extends <a href="Collection-Library-API#class-NodeExtendedNodeType">Node&lt;&lt;Entity&gt;&gt;</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next_internal_id</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>entity_id</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>internal_id</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( entity_id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td></td><td></td></tr>
<tr>
<td>activate()</td><td></td><td></td></tr>
<tr>
<td>attach&#95;script( new_script:<a href="Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
<tr>
<td>change&#95;script( new_script:<a href="Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>deactivate()</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>find( id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a>, [arg=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>], &up )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>get( id:<a href="Core-Library-API#enum-GlobalID">GlobalID</a>, [arg=undefined:<a href="Core-Library-API#class-Variant-compound">Variant</a>] )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>h&#95;flip()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hide()</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>init&#95;clone( existing:<a href="Entity-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>is&#95;hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pointer&#95;passthrough()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;tangible()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;visible()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;activate()</td><td></td><td></td></tr>
<tr>
<td>on&#95;begin&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;begin&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>on&#95;deactivate()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw&#95;over()</td><td></td><td></td></tr>
<tr>
<td>on&#95;end&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;end&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on&#95;hide()</td><td></td><td></td></tr>
<tr>
<td>on&#95;show()</td><td></td><td></td></tr>
<tr>
<td>on&#95;start()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;h&#95;flip( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;pointer&#95;passthrough( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;tangible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;visible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;v&#95;flip( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>show()</td><td></td><td></td></tr>
<tr>
<td>start()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>v&#95;flip()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# Entity2D.rogue
<a name="class-Entity-D"><h2>class Entity2D</h2></a>

extends <a href="Entity-Library-API#class-Entity">Entity</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>entity_id</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>internal_id</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>natural_size</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>rotation</td><td><a href="Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>scale</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>scale_z</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>z</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( natural_size:<a href="Geometry-Library-API#class-XY-compound">XY</a>, [script=null:<a href="Entity-Library-API#class-EntityScript">EntityScript</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( script:<a href="Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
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
<td>cloned()</td><td><a href="Entity-Library-API#class-Entity2D">Entity2D</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>init&#95;clone( existing:<a href="Entity-Library-API#class-Entity2D">Entity2D</a> )</td><td></td><td></td></tr>
<tr>
<td>reset&#95;size( natural_size:<a href="Geometry-Library-API#class-XY-compound">XY</a>, [scale=XY(1.0):<a href="Geometry-Library-API#class-XY-compound">XY</a>] )</td><td></td><td></td></tr>
<tr>
<td>rotation&#95;x()</td><td><a href="Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>rotation&#95;y()</td><td><a href="Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>rotation&#95;z()</td><td><a href="Math-Library-API#class-Radians-compound">Radians</a></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;fill( bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;fill( size:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;fit( bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;fit( size:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;height( height:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>scale&#95;to&#95;width( width:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( degrees:<a href="Math-Library-API#class-Degrees-compound">Degrees</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( degrees:<a href="Geometry-Library-API#class-DegreesXYZ-compound">DegreesXYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( radians:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( radians:<a href="Geometry-Library-API#class-RadiansXYZ-compound">RadiansXYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( rotation:<a href="Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation&#95;x( radians:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation&#95;y( radians:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation&#95;z( radians:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( natural_size:<a href="Geometry-Library-API#class-XY-compound">XY</a>, scale:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( size:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# Entity3D.rogue
<a name="class-Entity-D"><h2>class Entity3D</h2></a>

extends <a href="Entity-Library-API#class-Entity">Entity</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>entity_id</td><td><a href="Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>internal_id</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>rotation</td><td><a href="Math-Library-API#class-Quaternion-compound">Quaternion</a></td><td></td></tr>
<tr>
<td>scale</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Entity-Library-API#class-Entity3D">Entity3D</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;position( pos:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;position( position:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( rotation:<a href="Math-Library-API#class-Quaternion-compound">Quaternion</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( z:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( s:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scale( scale:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( size:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( sz:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


# EntityScript.rogue
<a name="class-Entity-DScript"><h2>class Entity2DScript</h2></a>

extends <a href="Entity-Library-API#class-EntityScript">EntityScript</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>entity</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>is_started</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_state</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( entity:<a href="Entity-Library-API#class-Entity2D">Entity2D</a> )</td><td></td><td></td></tr>
<tr>
<td>entity()</td><td><a href="Entity-Library-API#class-Entity2D">Entity2D</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>set&#95;position( position:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-EntityScript"><h2>class EntityScript</h2></a>

extends <a href="Control-Library-API#class-ActiveStateExtendedType">ActiveState&lt;&lt;EntityScript&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>concurrent_state</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>entity</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>is_exited</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
flag that assists when states finish outside of updated() </td></tr>
<tr>
<td>is_started</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next_state</td><td><a href="Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( entity:<a href="Entity-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>change&#95;script( new_script:<a href="Entity-Library-API#class-EntityScript">EntityScript</a> )</td><td></td><td></td></tr>
<tr>
<td>entity()</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw&#95;over()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update&#95;layout()</td><td></td><td></td></tr>
</table>


# Properties.rogue
<a name="class-Properties-OBcompoundCB"><h2>class Properties [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( entity:<a href="Entity-Library-API#class-Entity">Entity</a> )</td><td><a href="Entity-Library-API#class-Properties-compound">Properties</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>entity</td><td><a href="Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Entity-Library-API#class-Properties-compound">Properties</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>set( name:<a href="Core-Library-API#class-String">String</a>, value:<a href="Core-Library-API#class-Variant-compound">Variant</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Properties&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


