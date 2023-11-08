<a name="UI"><h1>UI</h1></a>

## ConditionalEntityCollector.rogue
<a name="class-ConditionalEntityCollectorOAOA$EntityTypeCACA-OBcompoundCB"><h3>class ConditionalEntityCollector<<$EntityType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( ancestor:<a href="UI-Library-API#class-Entity">Entity</a>, condition:Function($EntityType)-&gt;Logical, all:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="UI-Library-API#class-ConditionalEntityCollectorEntityType-compound">ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>all</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ancestor</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>condition</td><td>Function($EntityType)-&gt;Logical</td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="#class-ListDataType">$EntityType[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on_end_use( list:<a href="#class-ListDataType">$EntityType[]</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#class-ConditionalEntityCollectorEntityType-compound">ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## DirtyRegionTracker.rogue
<a name="class-DirtyRegionTracker"><h3>class DirtyRegionTracker</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="Core-Library-API#class-Poolable-OBaspectCB">class Poolable [aspect]</a>
#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>on_return_to_pool()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="#class-ListDataType">IntBox[]</a></td><td></td></tr>
<tr>
<td>add( drawable:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>add( region:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>on_end_use( list:<a href="#class-ListDataType">IntBox[]</a> )</td><td></td><td></td></tr>
</table>


<a name="class-SimpleDirtyRegionTracker"><h3>class SimpleDirtyRegionTracker</h3></a>

extends <a href="UI-Library-API#class-DirtyRegionTracker">DirtyRegionTracker</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>dirty_bounds</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="#class-ListDataType">IntBox[]</a></td><td></td></tr>
<tr>
<td>add( drawable:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>add( region:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


## Drawable2D.rogue
<a name="class-Drawable-D"><h3>class Drawable2D</h3></a>

extends <a href="UI-Library-API#class-Entity">Entity</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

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
<td>after_draw()</td><td></td><td></td></tr>
<tr>
<td>after_resize()</td><td></td><td></td></tr>
<tr>
<td>alignment()</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>bounds()</td><td><a href="Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>clip()</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>display_bounds()</td><td><a href="Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>display_position()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>draw_children()</td><td></td><td>
Overridden in UIComponent.<br><br>Each UIComponent (including UI) manages drawing all of its descendants down to and includingother UIComponent objects but not descending into them. In other words, each UIComponent draws itsown descendants.</td></tr>
<tr>
<td>font()</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>has_weight()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>needs_redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_draw()</td><td></td><td></td></tr>
<tr>
<td>on_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>on_resize()</td><td></td><td></td></tr>
<tr>
<td>on_update_layout()</td><td></td><td></td></tr>
<tr>
<td>parent_drawable()</td><td><a href="UI-Library-API#class-Drawable2D">Drawable2D</a></td><td></td></tr>
<tr>
<td>request_layout()</td><td></td><td></td></tr>
<tr>
<td>request_redraw()</td><td></td><td></td></tr>
<tr>
<td>save_display_state()</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>update_display_state()</td><td></td><td></td></tr>
<tr>
<td>weight()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>contains( drawable:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>find( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-Drawable2D">Drawable2D</a></td><td>
Find the last child that contains 'pos'.</td></tr>
<tr>
<td>on_resize( callback:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>set_alignment( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set_anchor( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set_bounds( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>set_clip( clip_bounds:<a href="#class-OptionalDataType-compound">IntBox?</a> )</td><td></td><td></td></tr>
<tr>
<td>set_draw_order( new_draw_order:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_fixed_height( h:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_fixed_size( new_fixed_size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_fixed_width( w:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_font( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set_height( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_rotation( value:<a href="Math-Library-API#class-Radians-compound">Radians</a> )</td><td></td><td></td></tr>
<tr>
<td>set_rotation( value:<a href="Geometry-Library-API#class-XYZ-compound">XYZ</a> )</td><td></td><td></td></tr>
<tr>
<td>set_size( value:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_structure_modified( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_weight( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_width( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


## DynamicProperty.rogue
<a name="class-AlignmentProperty"><h3>class AlignmentProperty</h3></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>alignment()</td><td><a href="#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>set_alignment( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
</table>


<a name="class-DynamicProperties-OBsingletonCB"><h3>class DynamicProperties [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>alignment( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>font( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>has_weight( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>set_alignment( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set_font( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set_on_resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, fn:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>set_weight( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a>, value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>weight( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-DynamicProperty"><h3>class DynamicProperty</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>alignment()</td><td><a href="#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>font()</td><td><a href="#class-OptionalDataType-compound">UIFont?</a></td><td></td></tr>
<tr>
<td>has_weight()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>on_resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>set_alignment( value:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>set_font( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set_on_resize( fn:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>set_weight( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


<a name="class-FontProperty"><h3>class FontProperty</h3></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>font()</td><td><a href="#class-OptionalDataType-compound">UIFont?</a></td><td></td></tr>
<tr>
<td>set_font( value:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ResizeCallbackProperty"><h3>class ResizeCallbackProperty</h3></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fn</td><td>Function(Drawable2D)</td><td></td></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fn:Function(Drawable2D) )</td><td></td><td></td></tr>
<tr>
<td>on_resize( entity:<a href="UI-Library-API#class-Drawable2D">Drawable2D</a> )</td><td></td><td></td></tr>
<tr>
<td>set_on_resize( fn:Function(Drawable2D) )</td><td></td><td></td></tr>
</table>


<a name="class-WeightProperty"><h3>class WeightProperty</h3></a>

extends <a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next</td><td><a href="UI-Library-API#class-DynamicProperty">DynamicProperty</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>has_weight()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>set_weight( value:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


## Entity.rogue
<a name="class-Entity"><h3>class Entity</h3></a>

extends <a href="#class-NodeExtendedNodeType">Node&lt;&lt;Entity&gt;&gt;</a>


#### Properties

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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>after_update()</td><td></td><td></td></tr>
<tr>
<td>capture_keyboard_focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>capture_pointer_focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>clip_content()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>dead()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>destroy()</td><td></td><td></td></tr>
<tr>
<td>die()</td><td></td><td></td></tr>
<tr>
<td>first_child<<$OfType>>()</td><td>$OfType</td><td></td></tr>
<tr>
<td>has_keyboard_focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has_pointer_focus()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hide()</td><td></td><td></td></tr>
<tr>
<td>initialized()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>input_disabled()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_fixed_height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_fixed_width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_shrink_to_fit_height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_shrink_to_fit_width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ui_component()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>needs_layout()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>needs_redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_destroy()</td><td></td><td></td></tr>
<tr>
<td>on_init()</td><td></td><td></td></tr>
<tr>
<td>on_release_keyboard_focus()</td><td></td><td></td></tr>
<tr>
<td>on_release_pointer_focus()</td><td></td><td></td></tr>
<tr>
<td>on_update()</td><td></td><td></td></tr>
<tr>
<td>release_keyboard_focus()</td><td></td><td></td></tr>
<tr>
<td>release_pointer_focus()</td><td></td><td></td></tr>
<tr>
<td>show()</td><td></td><td></td></tr>
<tr>
<td>update()</td><td></td><td></td></tr>
<tr>
<td>visible()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>after( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>collect<<$EntityType>>( &all )</td><td><a href="UI-Library-API#class-EntityCollectorEntityType-compound">EntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td>
Returns an EntityCollector that can be 'use'd to obtain a listof descendent entities that are instanceOf $EntityType.<br><br>Parents will be placed in the list ahead of children.<br><br>Entities that are instanceOf UIComponent are collected but are not recursed intounless the &amp;all flag is used.<br><br>USAGE e.g.<br>&nbsp;&nbsp;use drawables = view.collect&lt;&lt;Drawable2D&gt;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;forEach (drawable in drawables) ...<br>&nbsp;&nbsp;endUse<br></td></tr>
<tr>
<td>collect<<$EntityType>>( condition:Function($EntityType)-&gt;Logical, &all )</td><td><a href="UI-Library-API#class-ConditionalEntityCollectorEntityType-compound">ConditionalEntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td></td></tr>
<tr>
<td>collect_children<<$EntityType>>( list:<a href="#class-ListDataType">$EntityType[]</a>, &all )</td><td></td><td></td></tr>
<tr>
<td>collect_children<<$EntityType>>( list:<a href="#class-ListDataType">$EntityType[]</a>, condition:Function($EntityType)-&gt;Logical, &all )</td><td></td><td></td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last</td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last</td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last</td></tr>
<tr>
<td>dispatch( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td>
Send input events to children in reverse order because the top layer comes last</td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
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
<td>on( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>set_clip_content( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_dead( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_hidden( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_initialized( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_input_disabled( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_fixed_height( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_fixed_width( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_shrink_to_fit_height( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_shrink_to_fit_width( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_needs_layout( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_needs_redraw( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_visible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
</table>


## EntityCollector.rogue
<a name="class-EntityCollectorOAOA$EntityTypeCACA-OBcompoundCB"><h3>class EntityCollector<<$EntityType>> [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( ancestor:<a href="UI-Library-API#class-Entity">Entity</a>, all:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="UI-Library-API#class-EntityCollectorEntityType-compound">EntityCollector&lt;&lt;$EntityType&gt;&gt;</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>all</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>ancestor</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="#class-ListDataType">$EntityType[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;EntityCollector&lt;&lt;$EntityType&gt;&gt;&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on_end_use( list:<a href="#class-ListDataType">$EntityType[]</a> )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#class-EntityCollectorEntityType-compound">EntityCollector&lt;&lt;$EntityType&gt;&gt;</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## Event.rogue
<a name="class-Event"><h3>class Event</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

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


<a name="class-KeyEvent"><h3>class KeyEvent</h3></a>

extends <a href="UI-Library-API#class-Event">Event</a>


#### Properties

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
if keycode == Keycode.UNICODE then 'syscode' contains unicode value</td></tr>
<tr>
<td>modifier_key_state</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>syscode</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, syscode:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, is_press:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, is_repeat:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, [modifier_key_state=Keyboard.modifier_key_state:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-KeyEvent">KeyEvent</a></td><td></td></tr>
<tr>
<td>is_alt_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_control_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_os_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_shift_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unicode()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>is_press( _keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release( _keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_repeat( _keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-PointerEvent"><h3>class PointerEvent</h3></a>

extends <a href="UI-Library-API#class-Event">Event</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cancelled</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
When a touch event in progress is interrupted then a RELEASE event is sentwith .cancelled==true.</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( type:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, delta:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, cancelled:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>is_drag_move()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_drag_start()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_drag_stop()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_move()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_press()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_press_left()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_press_middle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_press_right()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release_left()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release_middle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release_right()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>is_press( button_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_release( button_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator+( offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>operator-( offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
</table>


<a name="class-ScrollEvent"><h3>class ScrollEvent</h3></a>

extends <a href="UI-Library-API#class-Event">Event</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>delta</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>density</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>in_progress</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
macOS: in_progress means that either the finger is still resting on the Magic Mouse/trackpador that a "momentum scroll" is active. Either way scroll events are guaranteed to continueto be received until one where 'in_progress' is false.</td></tr>
<tr>
<td>is_consumed</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_momentum</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>precise</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
True for Apple Magic Mouse and Trackpad, AKA supports gestures and momentum.If this is true then is_progress and is_momentum are valid (and vice versa).</td></tr>
<tr>
<td>refcount</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( delta:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, precise:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, in_progress:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, is_momentum:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, [density=1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScrollRate"><h3>class ScrollRate</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


macOS with Magic Mouse or trackpad:- Tracks 0.25 seconds of continuous-gesture scroll data and accelerates<br>&nbsp;&nbsp;the scroll deltas to allow behavior similar to built-in OS scrolling.<br><br>Other OS or input device:- Scales each scroll delta by 'base_scale' with no acceleration.
#### Properties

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
<td>history_x</td><td><a href="#class-ListDataType">ScrollEvent[]</a></td><td></td></tr>
<tr>
<td>history_y</td><td><a href="#class-ListDataType">ScrollEvent[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( [base_scale=5:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>add( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td>
Returns the scaled or accelerated scroll-delta.</td></tr>
<tr>
<td>_process<<$history,$xy,$acceleration>>( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>_same_direction( v1:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, v2:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-TextEvent"><h3>class TextEvent</h3></a>

extends <a href="UI-Library-API#class-Event">Event</a>


#### Properties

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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( character:<a href="Core-Library-API#class-Character-primitive">Character</a>, text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-TextEvent">TextEvent</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>text()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( value:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## Keyboard.rogue
<a name="class-Keyboard-OBsingletonCB"><h3>class Keyboard [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>key_pressed</td><td><a href="#class-ListDataType">Logical[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear_pressed_keys()</td><td></td><td>
Clears the key_pressed array - used when window focus is lost and regained</td></tr>
<tr>
<td>is_alt_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_control_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_os_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_shift_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>modifier_key_state()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_key_pressed( keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-Keycode"><h3>class Keycode</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>shifted_keycode_to_unicode</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unicode_to_keycode</td><td><a href="#class-ListDataType">Int32[]</a></td><td></td></tr>
<tr>
<td>unicode_to_shift_state</td><td><a href="#class-ListDataType">Logical[]</a></td><td></td></tr>
<tr>
<td>unshifted_keycode_to_unicode</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>keycode_to_unicode( keycode:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, is_shift_pressed:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>unicode_to_keycode( unicode:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td>(Int32,Logical)</td><td>
keycode, is_shifted</td></tr>
</table>


## Placement2D.rogue
<a name="class-Placement-D-OBcompoundCB"><h3>class Placement2D [compound]</h3></a>


#### Properties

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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>display_bounds()</td><td><a href="Geometry-Library-API#class-IntBox-compound">IntBox</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;Placement2D&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="UI-Library-API#class-Placement2D-compound">Placement2D</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## Pointer.rogue
<a name="class-Pointer-OBsingletonCB"><h3>class Pointer [singleton]</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="#class-OptionalDataType-compound">IntXY?</a></td><td>
of most recently active press (may be still active)</td></tr>
<tr>
<td>positions</td><td><a href="#class-ListDataType">IntXY[]</a></td><td>
of active presses</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>press_count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>closest_pointer_index( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
</table>


## UI.rogue
<a name="class-UI"><h3>class UI</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>active</td><td><a href="UI-Library-API#class-UI">UI</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>activate()</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>clear_focus()</td><td></td><td></td></tr>
<tr>
<td>clip()</td><td><a href="#class-OptionalDataType-compound">IntBox?</a></td><td></td></tr>
<tr>
<td>default_font()</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>dirty_region_tracker()</td><td><a href="UI-Library-API#class-DirtyRegionTracker">DirtyRegionTracker</a></td><td></td></tr>
<tr>
<td>drag_threshold()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>needs_redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release_keyboard_focus()</td><td></td><td></td></tr>
<tr>
<td>release_pointer_focus()</td><td></td><td></td></tr>
<tr>
<td>request_redraw()</td><td></td><td></td></tr>
<tr>
<td>update()</td><td></td><td>
Must update before layout so that new components created in update() can bemeasured in update_layout()</td></tr>
<tr>
<td>update_display_state()</td><td></td><td></td></tr>
<tr>
<td>update_layout()</td><td></td><td></td></tr>
<tr>
<td>contains( pos:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>request_redraw( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>set_bounds( value:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>set_clip( clip:<a href="#class-OptionalDataType-compound">IntBox?</a> )</td><td></td><td></td></tr>
</table>


## UIBorder.rogue
<a name="class-UIBorder"><h3>class UIBorder</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a>, left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-Entity">Entity</a>, size:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure_height( container_height:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_width( container_width:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update_layout_height( container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_layout_placement( container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_layout_width( container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## UIComponent.rogue
<a name="class-UIComponent"><h3>class UIComponent</h3></a>

extends <a href="UI-Library-API#class-Drawable2D">Drawable2D</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>after_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>after_update_layout()</td><td></td><td></td></tr>
<tr>
<td>draw_children()</td><td></td><td>
Each UIComponent (including UI) manages drawing all of its descendants down to and includingother UIComponent objects but not descending into them. In other words, each UIComponent draws itsown descendants.</td></tr>
<tr>
<td>expand_to_fill()</td><td></td><td></td></tr>
<tr>
<td>expand_to_fill_height()</td><td></td><td></td></tr>
<tr>
<td>expand_to_fill_width()</td><td></td><td></td></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>is_br()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_expand_to_fill_height()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_expand_to_fill_width()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ui_component()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>shrink_to_fit()</td><td></td><td></td></tr>
<tr>
<td>shrink_to_fit_height()</td><td></td><td></td></tr>
<tr>
<td>shrink_to_fit_width()</td><td></td><td></td></tr>
<tr>
<td>text_content()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>update_layout()</td><td></td><td>
Normally called on the top-level UI but can also be called on a nested componentsuch as a UIScrollView.</td></tr>
<tr>
<td>can_split_h( max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure_content_height( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_content_width( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_height( container_height:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_width( container_width:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>split_after( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>split_h( max_width:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>update_layout_height( container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_layout_placement( container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_layout_width( container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_heights( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_widths( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## UIContent.rogue
<a name="class-UIContent"><h3>class UIContent</h3></a>

extends <a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a>

incorporates <a href="IO-Library-API#class-PrintWriter-OBaspectCB">class PrintWriter [aspect]</a>, <a href="IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">class BufferedPrintWriter<<$buffer>> [aspect]</a>
#### Properties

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
for dirty rectangle tracking</td></tr>
<tr>
<td>line_spacing</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Extra pixels between lines</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( component:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>begin_new_group()</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>add( component:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>create_text( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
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
<td>set_font( new_font:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>set_indent( new_indent:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_widths( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## UIFiller.rogue
<a name="class-UIFiller"><h3>class UIFiller</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>h()</td><td><a href="UI-Library-API#class-UIFiller">UIFiller</a></td><td></td></tr>
<tr>
<td>v()</td><td><a href="UI-Library-API#class-UIFiller">UIFiller</a></td><td></td></tr>
</table>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


## UIFlowLayout.rogue
<a name="class-UIFlowLayout"><h3>class UIFlowLayout</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
<tr>
<td>line_spacing</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Extra pixels between lines</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>justify( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, i1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, i2:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>measure_height( container_height:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update_subcomponent_heights( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_widths( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## UIFont.rogue
<a name="class-UIFont"><h3>class UIFont</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>name</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>init( name:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="UI-Library-API#class-UIFont">UIFont</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, [anchor=Anchor.CENTER:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, container:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, anchor:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>measure( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>measure( text:<a href="Core-Library-API#class-String">String</a>, [i1=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [count=-1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


## UIHorizontalLayout.rogue
<a name="class-UIGeneratedHorizontalLayout"><h3>class UIGeneratedHorizontalLayout</h3></a>

extends <a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a>


Special subclass for operator overrides
#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


<a name="class-UIHorizontalLayout"><h3>class UIHorizontalLayout</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure_content_height( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_content_width( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_widths( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## UILabel.rogue
<a name="class-UILabel"><h3>class UILabel</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a>, [alignment=Anchor.CENTER:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a>, font:<a href="UI-Library-API#class-UIFont">UIFont</a>, [alignment=Anchor.CENTER:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>on_draw()</td><td></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure_height( container_height:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_width( container_width:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
</table>


## UILayout.rogue
<a name="class-UILayout"><h3>class UILayout</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>flow()</td><td><a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a></td><td></td></tr>
<tr>
<td>h()</td><td><a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a></td><td></td></tr>
<tr>
<td>list()</td><td><a href="UI-Library-API#class-UIList">UIList</a></td><td></td></tr>
<tr>
<td>stack()</td><td><a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a></td><td></td></tr>
<tr>
<td>table()</td><td><a href="UI-Library-API#class-UITableLayout">UITableLayout</a></td><td></td></tr>
<tr>
<td>v()</td><td><a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a></td><td></td></tr>
<tr>
<td>flow( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a></td><td></td></tr>
<tr>
<td>flow( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIFlowLayout">UIFlowLayout</a></td><td></td></tr>
<tr>
<td>h( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a></td><td></td></tr>
<tr>
<td>h( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIHorizontalLayout">UIHorizontalLayout</a></td><td></td></tr>
<tr>
<td>list( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIList">UIList</a></td><td></td></tr>
<tr>
<td>list( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIList">UIList</a></td><td></td></tr>
<tr>
<td>stack( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a></td><td></td></tr>
<tr>
<td>stack( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a></td><td></td></tr>
<tr>
<td>table( columns:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, rows:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UITableLayout">UITableLayout</a></td><td></td></tr>
<tr>
<td>table( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UITableLayout">UITableLayout</a></td><td></td></tr>
<tr>
<td>v( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a></td><td></td></tr>
<tr>
<td>v( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a></td><td></td></tr>
</table>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


## UIList.rogue
<a name="class-UIList"><h3>class UIList</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init_object()</td><td></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure_content_height( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update_subcomponent_heights( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


## UIScrollView.rogue
<a name="class-UIScrollView"><h3>class UIScrollView</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( content:<a href="UI-Library-API#class-UIComponent">UIComponent</a>, controller:<a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a> )</td><td></td><td></td></tr>
<tr>
<td>after_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>after_update()</td><td></td><td></td></tr>
<tr>
<td>bottom_offset()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
Result will be negative or zero.</td></tr>
<tr>
<td>content_height()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>create_controller()</td><td><a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a></td><td></td></tr>
<tr>
<td>needs_redraw()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>on_update()</td><td></td><td></td></tr>
<tr>
<td>on_update_layout()</td><td></td><td></td></tr>
<tr>
<td>save_display_state()</td><td></td><td></td></tr>
<tr>
<td>scroll_to_bottom()</td><td></td><td></td></tr>
<tr>
<td>scroll_to_top()</td><td></td><td></td></tr>
<tr>
<td>top_offset()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on_select( e_press:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a>, e_release:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td>
UIScrollView consumes any original press event in preparation for dragging.If a release comes without turning into a drag, this pair of press/release eventsshould be dispatched to the appropriate subcomponent.</td></tr>
<tr>
<td>on_select_background( position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll_to( content_offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll_to( vertical_offset:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>set_content_offset( content_offset:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_content_offset( offset:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


## UIScrollViewController.rogue
<a name="class-StandardUIScrollViewController"><h3>class StandardUIScrollViewController</h3></a>

extends <a href="UI-Library-API#class-UIScrollViewController">UIScrollViewController</a>


#### Properties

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
<td>drag_deltas</td><td><a href="#class-ListDataType">IntXY[]</a></td><td></td></tr>
<tr>
<td>drag_delta</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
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
<td>scrolling_to</td><td><a href="#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
<tr>
<td>tracks_bottom</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>velocity</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>view</td><td><a href="UI-Library-API#class-UIScrollView">UIScrollView</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>after_update_layout()</td><td></td><td></td></tr>
<tr>
<td>default_scroll_rate()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>on_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>on_update()</td><td></td><td></td></tr>
<tr>
<td>on_update_tick()</td><td></td><td></td></tr>
<tr>
<td>scroll_to_bottom()</td><td></td><td></td></tr>
<tr>
<td>scroll_to_top()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll( delta:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, &clamp )</td><td></td><td></td></tr>
<tr>
<td>scroll_to( content_offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_content_offset( new_offset:<a href="Geometry-Library-API#class-XY-compound">XY</a>, clamp:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UIScrollViewController"><h3>class UIScrollViewController</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>view</td><td><a href="UI-Library-API#class-UIScrollView">UIScrollView</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( view:<a href="UI-Library-API#class-UIScrollView">UIScrollView</a> )</td><td></td><td></td></tr>
<tr>
<td>after_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>after_update()</td><td></td><td></td></tr>
<tr>
<td>after_update_layout()</td><td></td><td></td></tr>
<tr>
<td>content_offset()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>on_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>on_update()</td><td></td><td></td></tr>
<tr>
<td>on_update_layout()</td><td></td><td></td></tr>
<tr>
<td>scroll_to_bottom()</td><td></td><td></td></tr>
<tr>
<td>scroll_to_top()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>scroll_to( new_offset:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_content_offset( new_offset:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


## UISpacer.rogue
<a name="class-UISpacer"><h3>class UISpacer</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>h( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UISpacer">UISpacer</a></td><td></td></tr>
<tr>
<td>v( height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UISpacer">UISpacer</a></td><td></td></tr>
</table>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


## UIStackLayout.rogue
<a name="class-UIGeneratedStackLayout"><h3>class UIGeneratedStackLayout</h3></a>

extends <a href="UI-Library-API#class-UIStackLayout">UIStackLayout</a>


Special subclass for operator overrides
#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


<a name="class-UIStackLayout"><h3>class UIStackLayout</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


Base class UIComponent implements stack layout, so this class just formalizesthat inherited functionality as a UILayout.
#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


## UITableLayout.rogue
<a name="class-UITableColumnInfo"><h3>class UITableColumnInfo</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fixed_width</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
computed</td></tr>
</table>


<a name="class-UITableEmptyCell"><h3>class UITableEmptyCell</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


<a name="class-UITableLayout"><h3>class UITableLayout</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>cell_span</td><td><a href="#class-ListDataType">IntXY[]</a></td><td></td></tr>
<tr>
<td>columns</td><td><a href="#class-ListDataType">UITableColumnInfo[]</a></td><td></td></tr>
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
for dirty rectangle tracking</td></tr>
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
<td>rows</td><td><a href="#class-ListDataType">UITableRowInfo[]</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( column_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, row_count:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>add_row()</td><td></td><td></td></tr>
<tr>
<td>draw_children()</td><td></td><td></td></tr>
<tr>
<td>add( component:<a href="UI-Library-API#class-Entity">Entity</a> )</td><td></td><td></td></tr>
<tr>
<td>add( component:<a href="UI-Library-API#class-Entity">Entity</a>, span:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>column( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UITableColumnInfo">UITableColumnInfo</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>get( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>index_of( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_content_height( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_content_width( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_height( container_height:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_width( container_width:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>resize( new_columns:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_rows:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>row( j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UITableRowInfo">UITableRowInfo</a></td><td></td></tr>
<tr>
<td>set( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, component:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td></td><td></td></tr>
<tr>
<td>set( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, component:<a href="UI-Library-API#class-UIComponent">UIComponent</a>, span:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>set_span( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_span:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>span( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>update_subcomponent_heights( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_widths( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>_advance_next_empty()</td><td></td><td></td></tr>
<tr>
<td>_column_width( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>_row_height( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>_set_span_shadow( x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, w:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, h:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>_spanned_height( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>_spanned_width( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, j:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-UITableRowInfo"><h3>class UITableRowInfo</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fixed_height</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


## UIText.rogue
<a name="class-UIText"><h3>class UIText</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Core-Library-API#class-String">String</a>, font:<a href="UI-Library-API#class-UIFont">UIFont</a> )</td><td></td><td></td></tr>
<tr>
<td>is_br()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_draw()</td><td></td><td></td></tr>
<tr>
<td>on_prepare_layout()</td><td></td><td></td></tr>
<tr>
<td>text_content()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>can_split_h( max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>create_text( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>split_after( i:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>split_h( max_width:<a href="#class-OptionalDataType-compound">Int32?</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
<tr>
<td>_extended_description( table:<a href="Core-Library-API#class-Value-compound">Value</a> )</td><td></td><td></td></tr>
<tr>
<td>_split_at( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


## UIVerticalLayout.rogue
<a name="class-UIGeneratedVerticalLayout"><h3>class UIGeneratedVerticalLayout</h3></a>

extends <a href="UI-Library-API#class-UIVerticalLayout">UIVerticalLayout</a>


Special subclass for operator overrides
#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="UI-Library-API#class-UIComponent">UIComponent</a> )</td><td><a href="UI-Library-API#class-UIComponent">UIComponent</a></td><td></td></tr>
</table>


<a name="class-UIVerticalLayout"><h3>class UIVerticalLayout</h3></a>

extends <a href="UI-Library-API#class-UILayout">UILayout</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>measure_content_height( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>measure_content_width( subcomponents:<a href="#class-ListDataType">UIComponent[]</a> )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td></td></tr>
<tr>
<td>update_subcomponent_heights( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>update_subcomponent_placement( subcomponents:<a href="#class-ListDataType">UIComponent[]</a>, container:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
</table>


## UIWidget.rogue
<a name="enum-UIWidgetState"><h3>enum UIWidgetState</h3></a>


#### Categories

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


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">UIWidgetState[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a></td><td></td></tr>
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
<td>operator==( other:<a href="UI-Library-API#enum-UIWidgetState">UIWidgetState</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-UIWidget"><h3>class UIWidget</h3></a>

extends <a href="UI-Library-API#class-UIComponent">UIComponent</a>


#### Properties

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
for dirty rectangle tracking</td></tr>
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


#### Methods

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
<td>handle_select()</td><td></td><td></td></tr>
<tr>
<td>is_disabled()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_idle()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pressed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_targeted()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_select()</td><td></td><td></td></tr>
<tr>
<td>release_pointer_focus()</td><td></td><td></td></tr>
<tr>
<td>dispatch_on<<$VisitorType>>( visitor:$VisitorType )</td><td><a href="UI-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch_on_visit<<$VisitorType>>( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on_select( on_select_callback:Function() )</td><td></td><td></td></tr>
<tr>
<td>set_disabled( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_visible( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_on_select( on_select_callback:Function() )</td><td></td><td></td></tr>
</table>


