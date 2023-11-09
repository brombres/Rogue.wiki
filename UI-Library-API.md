# ConditionalEntityCollector.rogue
<a name="class-ConditionalEntityCollectorOAOA$EntityTypeCACA-OBcompoundCB"><h2>class ConditionalEntityCollector<<$EntityType>> [compound]</h2></a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( ancestor:<a href="UI-Library-API#class-Entity">Entity</a>, condition:Function($EntityType)-&gt;Logical, [all=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="UI-Library-API#class-ConditionalEntityCollectorEntityType-compound">ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>all</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ancestor</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>condition</td><td>Function($EntityType)-&gt;Logical</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListDataType">$EntityType[]</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( list:<a href="Collection-Library-API#class-ListDataType">$EntityType[]</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#class-ConditionalEntityCollectorEntityType-compound">ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# DirtyRegionTracker.rogue
<a name="class-DirtyRegionTracker"><h2>class DirtyRegionTracker</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">Poolable</a>
### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( drawable:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>add( region:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>on&#95;return&#95;to&#95;pool()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListDataType">IntBox[]</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( list:<a href="Collection-Library-API#class-ListDataType">IntBox[]</a> )</td><td></td><td></td></tr>
</table>


<a name="class-SimpleDirtyRegionTracker"><h2>class SimpleDirtyRegionTracker</h2></a>

extends <a href="UI-Library-API#class-DirtyRegionTracker">DirtyRegionTracker</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>dirty_bounds</td><td><a href="Core-Library-API#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add( drawable:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>add( region:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListDataType">IntBox[]</a></td><td></td></tr>
</table>


# Drawable2D.rogue
<a name="class-Drawable-D"><h2>class Drawable2D</h2></a>

extends <a href="UI-Library-API#class-Entity">Entity</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>after&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>after&#95;resize()</td><td></td><td></td></tr>
<tr>
<td>alignment()</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>bounds()</td><td><a href="Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>clip()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>contains( drawable:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>display&#95;bounds()</td><td><a href="Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>display&#95;position()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>draw&#95;children()</td><td></td><td>
Overridden in UIComponent. <br><br>Each UIComponent (including UI) manages drawing all of its descendants down to and including other UIComponent objects but not descending into them. In other words, each UIComponent draws its own descendants. </td></tr>
<tr>
<td>find( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-Drawable2D">Drawable2D</a></td><td>
Find the last child that contains 'pos'. </td></tr>
<tr>
<td>font()</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>has&#95;weight()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>needs&#95;redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;resize()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;resize( callback:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>parent&#95;drawable()</td><td><a href="UI-Library-API#class-Drawable2D">Drawable2D</a></td><td></td></tr>
<tr>
<td>request&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>request&#95;redraw()</td><td></td><td></td></tr>
<tr>
<td>save&#95;display&#95;state()</td><td></td><td></td></tr>
<tr>
<td>set&#95;alignment( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;anchor( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;bounds( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( clip_bounds:<a href="Core-Library-API#class-OptionalDataType-compound">IntBox?</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;draw&#95;order( new_draw_order:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;fixed&#95;height( h:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;fixed&#95;size( new_fixed_size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;fixed&#95;width( w:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;font( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;height( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( value:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;rotation( value:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;size( value:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;structure&#95;modified( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;weight( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;width( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>update&#95;display&#95;state()</td><td></td><td></td></tr>
<tr>
<td>update( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>weight()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# DynamicProperty.rogue
<a name="class-AlignmentProperty"><h2>class AlignmentProperty</h2></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>alignment()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>set&#95;alignment( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
</table>


<a name="class-DynamicProperties-OBsingletonCB"><h2>class DynamicProperties [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>alignment( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>font( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>has&#95;weight( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;alignment( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;font( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;on&#95;resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, fn:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>set&#95;weight( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>weight( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-DynamicProperty"><h2>class DynamicProperty</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>alignment()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>font()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">UIFont?</a></td><td></td></tr>
<tr>
<td>has&#95;weight()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;alignment( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;font( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;on&#95;resize( fn:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>set&#95;weight( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>weight()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-FontProperty"><h2>class FontProperty</h2></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>font()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">UIFont?</a></td><td></td></tr>
<tr>
<td>set&#95;font( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ResizeCallbackProperty"><h2>class ResizeCallbackProperty</h2></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fn</td><td>Function(Drawable2D)</td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fn:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>on&#95;resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;on&#95;resize( fn:Function(Drawable2D) )</td><td></td><td></td></tr>
</table>


<a name="class-WeightProperty"><h2>class WeightProperty</h2></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>has&#95;weight()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set&#95;weight( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>weight()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# Entity.rogue
<a name="class-Entity"><h2>class Entity</h2></a>

extends <a href="Collection-Library-API#class-NodeExtendedNodeType">Node&lt;&lt;Entity&gt;&gt;</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>after&#95;update()</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>capture&#95;keyboard&#95;focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>capture&#95;pointer&#95;focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>clip&#95;content()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>collect&lt;&lt;$EntityType&gt;&gt;( &all )</td><td><a href="UI-Library-API#class-EntityCollectorEntityType-compound">EntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td>
Returns an EntityCollector that can be 'use'd to obtain a list of descendent entities that are instanceOf $EntityType. <br><br>Parents will be placed in the list ahead of children. <br><br>Entities that are instanceOf UIComponent are collected but are not recursed into unless the &amp;all flag is used. <br><br>USAGE e.g. <br>&nbsp;&nbsp;use drawables = view.collect&lt;&lt;Drawable2D&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;forEach (drawable in drawables) ...<br>&nbsp;&nbsp;endUse<br></td></tr>
<tr>
<td>collect&lt;&lt;$EntityType&gt;&gt;( condition:Function($EntityType)-&gt;Logical, &all )</td><td><a href="UI-Library-API#class-ConditionalEntityCollectorEntityType-compound">ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>collect&#95;children&lt;&lt;$EntityType&gt;&gt;( list:<a href="Collection-Library-API#class-ListDataType">$EntityType[]</a>, &all )</td><td></td><td></td></tr>
<tr>
<td>collect&#95;children&lt;&lt;$EntityType&gt;&gt;( list:<a href="Collection-Library-API#class-ListDataType">$EntityType[]</a>, condition:Function($EntityType)-&gt;Logical, &all )</td><td></td><td></td></tr>
<tr>
<td>dead()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>destroy()</td><td></td><td></td></tr>
<tr>
<td>die()</td><td></td><td></td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last </td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last </td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last </td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last </td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>first&#95;child&lt;&lt;$OfType&gt;&gt;()</td><td>$OfType</td><td></td></tr>
<tr>
<td>get( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>has&#95;keyboard&#95;focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;pointer&#95;focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hide()</td><td></td><td></td></tr>
<tr>
<td>initialized()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>input&#95;disabled()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;fixed&#95;height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;fixed&#95;width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;shrink&#95;to&#95;fit&#95;height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;shrink&#95;to&#95;fit&#95;width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;ui&#95;component()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>needs&#95;layout()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>needs&#95;redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;destroy()</td><td></td><td></td></tr>
<tr>
<td>on&#95;init()</td><td></td><td></td></tr>
<tr>
<td>on&#95;release&#95;keyboard&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>on&#95;release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>release&#95;keyboard&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip&#95;content( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;dead( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;hidden( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;initialized( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;input&#95;disabled( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;fixed&#95;height( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;fixed&#95;width( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;shrink&#95;to&#95;fit&#95;height( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;shrink&#95;to&#95;fit&#95;width( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;needs&#95;layout( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;needs&#95;redraw( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;visible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>show()</td><td></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>visible()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# EntityCollector.rogue
<a name="class-EntityCollectorOAOA$EntityTypeCACA-OBcompoundCB"><h2>class EntityCollector<<$EntityType>> [compound]</h2></a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( ancestor:<a href="UI-Library-API#class-Entity">Entity</a>, [all=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="UI-Library-API#class-EntityCollectorEntityType-compound">EntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>all</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ancestor</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Collection-Library-API#class-ListDataType">$EntityType[]</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( list:<a href="Collection-Library-API#class-ListDataType">$EntityType[]</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#class-EntityCollectorEntityType-compound">EntityCollector&lt;&lt;$EntityType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;EntityCollector&lt;&lt;$EntityType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Event.rogue
<a name="class-Event"><h2>class Event</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( [timestamp=System.execution_time_ms:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="UI-Library-API#class-Event">Event</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-Event">Event</a></td><td></td></tr>
<tr>
<td>consume()</td><td></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>retain()</td><td></td><td></td></tr>
</table>


<a name="class-KeyEvent"><h2>class KeyEvent</h2></a>

extends <a href="UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_press</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_repeat</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keycode</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
if keycode == Keycode.UNICODE then 'syscode' contains unicode value </td></tr>
<tr>
<td>modifier_key_state</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>syscode</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, syscode:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [is_press=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [is_repeat=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [modifier_key_state=Keyboard.modifier_key_state:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-KeyEvent">KeyEvent</a></td><td></td></tr>
<tr>
<td>is&#95;alt&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;control&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;os&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;shift&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press( _keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release( _keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;repeat( _keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unicode()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


<a name="class-PointerEvent"><h2>class PointerEvent</h2></a>

extends <a href="UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cancelled</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
When a touch event in progress is interrupted then a RELEASE event is sent with .cancelled==true. </td></tr>
<tr>
<td>delta</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>type</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( type:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, delta:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [cancelled=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>is&#95;drag&#95;move()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;drag&#95;start()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;drag&#95;stop()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;move()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press&#95;left()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press&#95;middle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press&#95;right()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release&#95;left()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release&#95;middle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release&#95;right()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press( button_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release( button_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator+( offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>operator-( offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScrollEvent"><h2>class ScrollEvent</h2></a>

extends <a href="UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>delta</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>density</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>in_progress</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
macOS: in_progress means that either the finger is still resting on the Magic Mouse/trackpad or that a "momentum scroll" is active. Either way scroll events are guaranteed to continue to be received until one where 'in_progress' is false. </td></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_momentum</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>precise</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
True for Apple Magic Mouse and Trackpad, AKA supports gestures and momentum. If this is true then is_progress and is_momentum are valid (and vice versa). </td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( delta:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, [precise=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [in_progress=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [is_momentum=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>], [density=1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScrollRate"><h2>class ScrollRate</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Description
macOS with Magic Mouse or trackpad: - Tracks 0.25 seconds of continuous-gesture scroll data and accelerates <br>&nbsp;&nbsp;the scroll deltas to allow behavior similar to built-in OS scrolling.<br><br>Other OS or input device: - Scales each scroll delta by 'base_scale' with no acceleration. 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>acceleration_x</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>acceleration_y</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>base_scale</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>delta</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>history_x</td><td><a href="Collection-Library-API#class-ListDataType">ScrollEvent[]</a></td><td></td></tr>
<tr>
<td>history_y</td><td><a href="Collection-Library-API#class-ListDataType">ScrollEvent[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( [base_scale=5:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>add( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns the scaled or accelerated scroll-delta. </td></tr>
</table>


<a name="class-TextEvent"><h2>class TextEvent</h2></a>

extends <a href="UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>character</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( character:<a href="Core-Library-API#class-Character-primitive">Character</a>, text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-TextEvent">TextEvent</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator==( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( value:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>text()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Keyboard.rogue
<a name="class-Keyboard-OBsingletonCB"><h2>class Keyboard [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>key_pressed</td><td><a href="Collection-Library-API#class-ListDataType">Logical[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear&#95;pressed&#95;keys()</td><td></td><td>
Clears the key_pressed array - used when window focus is lost and regained </td></tr>
<tr>
<td>is&#95;alt&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;control&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;os&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;shift&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;key&#95;pressed( keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>modifier&#95;key&#95;state()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-Keycode"><h2>class Keycode</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>shifted_keycode_to_unicode</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unicode_to_keycode</td><td><a href="Collection-Library-API#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>unicode_to_shift_state</td><td><a href="Collection-Library-API#class-ListDataType">Logical[]</a></td><td></td></tr>
<tr>
<td>unshifted_keycode_to_unicode</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>keycode&#95;to&#95;unicode( keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [is_shift_pressed=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>unicode&#95;to&#95;keycode( unicode:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td>(Int32,Logical)</td><td>
keycode, is_shifted </td></tr>
</table>


# Placement2D.rogue
<a name="class-Placement-D-OBcompoundCB"><h2>class Placement2D [compound]</h2></a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>anchor</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>display_position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>rotation</td><td><a href="Geometry-Library-API#class-XYZ-compound">XYZ</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>z</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>display&#95;bounds()</td><td><a href="Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#class-Placement2D-compound">Placement2D</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Placement2D&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Pointer.rogue
<a name="class-Pointer-OBsingletonCB"><h2>class Pointer [singleton]</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-OptionalDataType-compound">IntXY?</a></td><td>
of most recently active press (may be still active) </td></tr>
<tr>
<td>positions</td><td><a href="Collection-Library-API#class-ListDataType">IntXY[]</a></td><td>
of active presses </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>closest&#95;pointer&#95;index( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>press&#95;count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


# UI.rogue
<a name="class-UI"><h2>class UI</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>active</td><td><a href="UI-Library-API#class-UI">UI</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="Core-Library-API#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>default_font</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>dirty_region_tracker</td><td><a href="UI-Library-API#class-DirtyRegionTracker">DirtyRegionTracker</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>dt</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>keyboard_focus</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>pointer_focus</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>activate()</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>clear&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>clip()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>contains( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>default&#95;font()</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>dirty&#95;region&#95;tracker()</td><td><a href="UI-Library-API#class-DirtyRegionTracker">DirtyRegionTracker</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>drag&#95;threshold()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>needs&#95;redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release&#95;keyboard&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>request&#95;redraw()</td><td></td><td></td></tr>
<tr>
<td>request&#95;redraw( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;bounds( value:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( clip:<a href="Core-Library-API#class-OptionalDataType-compound">IntBox?</a> )</td><td></td><td></td></tr>
<tr>
<td>update()</td><td></td><td>
Must update before layout so that new components created in update() can be measured in update_layout() </td></tr>
<tr>
<td>update&#95;display&#95;state()</td><td></td><td></td></tr>
<tr>
<td>update&#95;layout()</td><td></td><td></td></tr>
</table>


# UIBorder.rogue
<a name="class-UIBorder"><h2>class UIBorder</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bottom</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>left</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>top</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a>, left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a>, size:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure&#95;height( container_height:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;width( container_width:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update&#95;layout&#95;height( container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;layout&#95;placement( container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;layout&#95;width( container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


# UIComponent.rogue
<a name="class-UIComponent"><h2>class UIComponent</h2></a>

extends <a href="UI-Library-API#class-Drawable2D">Drawable2D</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>after&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>after&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>can&#95;split&#95;h( max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>draw&#95;children()</td><td></td><td>
Each UIComponent (including UI) manages drawing all of its descendants down to and including other UIComponent objects but not descending into them. In other words, each UIComponent draws its own descendants. </td></tr>
<tr>
<td>expand&#95;to&#95;fill()</td><td></td><td></td></tr>
<tr>
<td>expand&#95;to&#95;fill&#95;height()</td><td></td><td></td></tr>
<tr>
<td>expand&#95;to&#95;fill&#95;width()</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>is&#95;br()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;expand&#95;to&#95;fill&#95;height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;expand&#95;to&#95;fill&#95;width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;ui&#95;component()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;height( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;width( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;height( container_height:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;width( container_width:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;height()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;width()</td><td></td><td></td></tr>
<tr>
<td>split&#95;after( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>split&#95;h( [max_width=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>text&#95;content()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>update&#95;layout()</td><td></td><td>
Normally called on the top-level UI but can also be called on a nested component such as a UIScrollView. </td></tr>
<tr>
<td>update&#95;layout&#95;height( container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;layout&#95;placement( container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;layout&#95;width( container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;heights( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;widths( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


# UIContent.rogue
<a name="class-UIContent"><h2>class UIContent</h2></a>

extends <a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>content_height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cur_group</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>line_spacing</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Extra pixels between lines </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>text_buffer</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( component:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>add( component:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>begin&#95;new&#95;group()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>create&#95;text( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>prepare&#95;layout()</td><td></td><td></td></tr>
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
<td>println( value:<a href="Core-Library-API#class-Real32-primitive">Real32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;font( new_font:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;indent( new_indent:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;widths( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


# UIFiller.rogue
<a name="class-UIFiller"><h2>class UIFiller</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>h()</td><td><a href="UI-Library-API#class-UIFiller">UIFiller</a></td><td></td></tr>
<tr>
<td>v()</td><td><a href="UI-Library-API#class-UIFiller">UIFiller</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


# UIFlowLayout.rogue
<a name="class-UIFlowLayout"><h2>class UIFlowLayout</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>content_height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>line_spacing</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Extra pixels between lines </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>justify( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>measure&#95;height( container_height:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;heights( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;widths( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


# UIFont.rogue
<a name="class-UIFont"><h2>class UIFont</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>init( name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, [anchor=Anchor.CENTER:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, container:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, anchor:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>measure( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>measure( text:<a href="Core-Library-API#class-String">String</a>, [i1=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [count=-1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# UIHorizontalLayout.rogue
<a name="class-UIGeneratedHorizontalLayout"><h2>class UIGeneratedHorizontalLayout</h2></a>

extends <a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a>


### Description
Special subclass for operator overrides 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


<a name="class-UIHorizontalLayout"><h2>class UIHorizontalLayout</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;height( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;width( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;widths( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


# UILabel.rogue
<a name="class-UILabel"><h2>class UILabel</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a>, [alignment=Anchor.CENTER:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a>, font:<a href="UI-Library-API#class-UIFont">UIFont</a>, [alignment=Anchor.CENTER:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure&#95;height( container_height:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;width( container_width:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
</table>


# UILayout.rogue
<a name="class-UILayout"><h2>class UILayout</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flow()</td><td><a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a></td><td></td></tr>
<tr>
<td>flow( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a></td><td></td></tr>
<tr>
<td>flow( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a></td><td></td></tr>
<tr>
<td>h()</td><td><a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a></td><td></td></tr>
<tr>
<td>h( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a></td><td></td></tr>
<tr>
<td>h( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a></td><td></td></tr>
<tr>
<td>list()</td><td><a href="UI-Library-API#class-UIList">UIList</a></td><td></td></tr>
<tr>
<td>list( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIList">UIList</a></td><td></td></tr>
<tr>
<td>list( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIList">UIList</a></td><td></td></tr>
<tr>
<td>stack()</td><td><a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a></td><td></td></tr>
<tr>
<td>stack( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a></td><td></td></tr>
<tr>
<td>stack( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a></td><td></td></tr>
<tr>
<td>table()</td><td><a href="UI-Library-API#class-UITableLayout">UITableLayout</a></td><td></td></tr>
<tr>
<td>table( columns:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, rows:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UITableLayout">UITableLayout</a></td><td></td></tr>
<tr>
<td>table( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UITableLayout">UITableLayout</a></td><td></td></tr>
<tr>
<td>v()</td><td><a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a></td><td></td></tr>
<tr>
<td>v( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a></td><td></td></tr>
<tr>
<td>v( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


# UIList.rogue
<a name="class-UIList"><h2>class UIList</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;height( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;heights( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


# UIScrollView.rogue
<a name="class-UIScrollView"><h2>class UIScrollView</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>controller</td><td><a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_content_offset</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a>, controller:<a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a> )</td><td></td><td></td></tr>
<tr>
<td>after&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>after&#95;update()</td><td></td><td></td></tr>
<tr>
<td>bottom&#95;offset()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Result will be negative or zero. </td></tr>
<tr>
<td>content&#95;height()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>create&#95;controller()</td><td><a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>needs&#95;redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;select( e_press:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a>, e_release:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td>
UIScrollView consumes any original press event in preparation for dragging. If a release comes without turning into a drag, this pair of press/release events should be dispatched to the appropriate subcomponent. </td></tr>
<tr>
<td>on&#95;select&#95;background( position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>save&#95;display&#95;state()</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to&#95;bottom()</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to&#95;top()</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to( content_offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to( vertical_offset:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;content&#95;offset( content_offset:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;content&#95;offset( offset:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>top&#95;offset()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


# UIScrollViewController.rogue
<a name="class-StandardUIScrollViewController"><h2>class StandardUIScrollViewController</h2></a>

extends <a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>active_scroll</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>allow_momentum_scroll</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>allow_overscroll</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>clamp_to_bounds</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>decay</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>drag_delta</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>drag_deltas</td><td><a href="Collection-Library-API#class-ListDataType">IntXY[]</a></td><td></td></tr>
<tr>
<td>drag_pos</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>drag_start</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>drag_time</td><td><a href="Utility-Library-API#class-Timer">Timer</a></td><td></td></tr>
<tr>
<td>is_dragging</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pressed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_scrolling_to_bottom</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_scrolling_to_top</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>scroll_rate</td><td><a href="UI-Library-API#class-ScrollRate">ScrollRate</a></td><td></td></tr>
<tr>
<td>scrolling_to</td><td><a href="Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>tracks_bottom</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>velocity</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>view</td><td><a href="UI-Library-API#class-UIScrollView">UIScrollView</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>after&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>default&#95;scroll&#95;rate()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>on&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update&#95;tick()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to&#95;bottom()</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to&#95;top()</td><td></td><td></td></tr>
<tr>
<td>scroll( delta:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, &clamp )</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to( content_offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;content&#95;offset( new_offset:<a href="Geometry-Library-API#class-XY-compound">XY</a>, clamp:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UIScrollViewController"><h2>class UIScrollViewController</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>view</td><td><a href="UI-Library-API#class-UIScrollView">UIScrollView</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( view:<a href="UI-Library-API#class-UIScrollView">UIScrollView</a> )</td><td></td><td></td></tr>
<tr>
<td>after&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>after&#95;update()</td><td></td><td></td></tr>
<tr>
<td>after&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>content&#95;offset()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>on&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to&#95;bottom()</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to&#95;top()</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to( new_offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;content&#95;offset( new_offset:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


# UISpacer.rogue
<a name="class-UISpacer"><h2>class UISpacer</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>h( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UISpacer">UISpacer</a></td><td></td></tr>
<tr>
<td>v( height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UISpacer">UISpacer</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


# UIStackLayout.rogue
<a name="class-UIGeneratedStackLayout"><h2>class UIGeneratedStackLayout</h2></a>

extends <a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a>


### Description
Special subclass for operator overrides 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


<a name="class-UIStackLayout"><h2>class UIStackLayout</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Description
Base class UIComponent implements stack layout, so this class just formalizes that inherited functionality as a UILayout. 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


# UITableLayout.rogue
<a name="class-UITableColumnInfo"><h2>class UITableColumnInfo</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fixed_width</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
computed </td></tr>
</table>


<a name="class-UITableEmptyCell"><h2>class UITableEmptyCell</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


<a name="class-UITableLayout"><h2>class UITableLayout</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cell_span</td><td><a href="Collection-Library-API#class-ListDataType">IntXY[]</a></td><td></td></tr>
<tr>
<td>columns</td><td><a href="Collection-Library-API#class-ListDataType">UITableColumnInfo[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>is_adding</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>next_empty</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>rows</td><td><a href="Collection-Library-API#class-ListDataType">UITableRowInfo[]</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( column_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, row_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>add&#95;row()</td><td></td><td></td></tr>
<tr>
<td>add( component:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>add( component:<a href="UI-Library-API#class-Entity">Entity</a>, span:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>column( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UITableColumnInfo">UITableColumnInfo</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>draw&#95;children()</td><td></td><td></td></tr>
<tr>
<td>get( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>index&#95;of( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;height( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;width( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;height( container_height:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;width( container_width:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>resize( new_columns:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_rows:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>row( j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UITableRowInfo">UITableRowInfo</a></td><td></td></tr>
<tr>
<td>set( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, component:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>set( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, component:<a href="UI-Library-API#class-UIComponent">UIComponent</a>, span:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;span( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_span:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>span( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;heights( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;widths( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UITableRowInfo"><h2>class UITableRowInfo</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fixed_height</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


# UIText.rogue
<a name="class-UIText"><h2>class UIText</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a>, font:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>can&#95;split&#95;h( max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>create&#95;text( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>is&#95;br()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;prepare&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>split&#95;after( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>split&#95;h( [max_width=null:<a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a>] )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>text&#95;content()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# UIVerticalLayout.rogue
<a name="class-UIGeneratedVerticalLayout"><h2>class UIGeneratedVerticalLayout</h2></a>

extends <a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a>


### Description
Special subclass for operator overrides 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


<a name="class-UIVerticalLayout"><h2>class UIVerticalLayout</h2></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;height( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure&#95;content&#95;width( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;heights( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;subcomponent&#95;placement( subcomponents:<a href="Collection-Library-API#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


# UIWidget.rogue
<a name="class-UIWidget"><h2>class UIWidget</h2></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw_order</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>last_placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td>
for dirty rectangle tracking </td></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>on_select_callback</td><td>Function()</td><td></td></tr>
<tr>
<td>parent</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>placement</td><td><a href="UI-Library-API#class-Placement2D-compound">Placement2D</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>widget_state</td><td><a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( component:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( label:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( label:<a href="Core-Library-API#class-String">String</a>, font:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>handle&#95;select()</td><td></td><td></td></tr>
<tr>
<td>is&#95;disabled()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;idle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;targeted()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;select()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;select( on_select_callback:Function() )</td><td></td><td></td></tr>
<tr>
<td>release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>set&#95;disabled( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;visible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;on&#95;select( on_select_callback:Function() )</td><td></td><td></td></tr>
</table>


<a name="enum-UIWidgetState"><h2>enum UIWidgetState</h2></a>


### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>IDLE</td><td>0</td><td></td></tr>
<tr>
<td>TARGETED</td><td>1</td><td></td></tr>
<tr>
<td>PRESSED</td><td>2</td><td></td></tr>
<tr>
<td>DISABLED</td><td>3</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-ListDataType">UIWidgetState[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Int32&gt;&gt;()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


