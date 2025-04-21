# AspectLayout.rogue
<a name="class-AlternateAspectLayout-OBcompoundCB"><h2>class AlternateAspectLayout [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( component:<a href="Standard/UI-Library-API#class-Component">Component</a>, min_aspect_ratio:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/UI-Library-API#class-AlternateAspectLayout-compound">AlternateAspectLayout</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>component</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>min_aspect_ratio</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#class-AlternateAspectLayout-compound">AlternateAspectLayout</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;AlternateAspectLayout&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-AspectLayout"><h2>class AspectLayout</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>alternates</td><td><a href="Standard/Collection-Library-API#class-ListDataType">AlternateAspectLayout[]</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>add&#95;alternate( component:<a href="Standard/UI-Library-API#class-Component">Component</a>, [min_aspect_ratio=0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-AspectLayout">AspectLayout</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# Border.rogue
<a name="class-Border"><h2>class Border</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>bottom</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is_proportional</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>left</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>right</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>top</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Border">Border</a></td><td></td></tr>
<tr>
<td>content&#95;position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>content&#95;size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>content&#95;size&#95;to&#95;layout&#95;size( content_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>fixed()</td><td></td><td></td></tr>
<tr>
<td>proportional()</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>set&#95;horizontal( horizontal_border_thickness:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;thickness( border_thickness:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;vertical( vertical_border_thickness:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
</table>


# Component.rogue
<a name="class-Component"><h2>class Component</h2></a>

extends <a href="Standard/Entity-Library-API#class-Entity">Entity</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( child:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td></td><td></td></tr>
<tr>
<td>init( fixed_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>align( alignment:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a> )</td><td></td><td></td></tr>
<tr>
<td>alignment()</td><td><a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>anchor()</td><td><a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a></td><td></td></tr>
<tr>
<td>begin&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;color()</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>bounds()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>capture&#95;pointer&#95;focus()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>collect&#95;child&#95;display&#95;components( list:<a href="Standard/Collection-Library-API#class-ListDataType">Component[]</a> )</td><td></td><td>
Collect child components that need to be laid out, skipping any meta-components. </td></tr>
<tr>
<td>collect&#95;display&#95;components( list:<a href="Standard/Collection-Library-API#class-ListDataType">Component[]</a> )</td><td></td><td></td></tr>
<tr>
<td>color()</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>contains( at_position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>content&#95;bounds()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>content&#95;display&#95;bounds()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>content&#95;position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>content&#95;size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>content&#95;size&#95;to&#95;layout&#95;size( content_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>dispatch( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch( e:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>display&#95;bounds()</td><td><a href="Standard/Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>display&#95;position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>end&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>expand&#95;to&#95;fill()</td><td></td><td></td></tr>
<tr>
<td>expand&#95;to&#95;fill&#95;height()</td><td></td><td></td></tr>
<tr>
<td>expand&#95;to&#95;fill&#95;width()</td><td></td><td></td></tr>
<tr>
<td>find( at_position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>find&#95;h&#95;split( max_width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Real?</a></td><td></td></tr>
<tr>
<td>first&#95;child&#95;component()</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>font()</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>has&#95;keyboard&#95;focus()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;pointer&#95;focus()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;br()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;display&#95;component()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
If false, this component is considered an informational meta-component. </td></tr>
<tr>
<td>is&#95;space()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>minimum&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>next&#95;component()</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;layout()</td><td></td><td>
Called at the beginning of layout </td></tr>
<tr>
<td>on&#95;release&#95;keyboard&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>on&#95;release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;layout( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td>
Called when this component's size has been set but before child component sizes are set. </td></tr>
<tr>
<td>on&#95;unhandled( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;unhandled( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;unhandled( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;unhandled( e:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>perform&#95;layout( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>release&#95;keyboard&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>request&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>request&#95;redraw()</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;child&#95;layout&#95;sizes()</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;child&#95;layout&#95;sizes( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>set&#95;anchor( anchor:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;aspect&#95;fill( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;aspect&#95;fill&#95;height( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;aspect&#95;fill&#95;width( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;aspect&#95;fit( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;aspect&#95;fit&#95;height( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;aspect&#95;fit&#95;width( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;content( content:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;fixed&#95;height( h:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;fixed&#95;size( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;fixed&#95;width( w:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;proportional&#95;height( h:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;proportional&#95;size( layout_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;proportional&#95;width( w:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;structure&#95;modified( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;height()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;width()</td><td></td><td></td></tr>
<tr>
<td>split&#95;h( split_position:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, components:<a href="Standard/Collection-Library-API#class-ListDataType">Component[]</a>, component_i:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UIGeneratedStack"><h2>class UIGeneratedStack</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-UIGeneratedStack">UIGeneratedStack</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator|( rhs:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
</table>


# ComponentSizeInfo.rogue
<a name="class-ComponentSizeInfo-OBcompoundCB"><h2>class ComponentSizeInfo [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( component:<a href="Standard/UI-Library-API#class-Component">Component</a>, min_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, max_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/UI-Library-API#class-ComponentSizeInfo-compound">ComponentSizeInfo</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>component</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>max_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>min_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#class-ComponentSizeInfo-compound">ComponentSizeInfo</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ComponentSizeInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Event.rogue
<a name="class-Event"><h2>class Event</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_consumed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( [timestamp=System.execution_time_ms:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/UI-Library-API#class-Event">Event</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Event">Event</a></td><td></td></tr>
<tr>
<td>consume()</td><td></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>retain()</td><td></td><td></td></tr>
</table>


<a name="class-KeyEvent"><h2>class KeyEvent</h2></a>

extends <a href="Standard/UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_consumed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_press</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_repeat</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keycode</td><td><a href="Standard/UI-Library-API#enum-Keycode">Keycode</a></td><td></td></tr>
<tr>
<td>modifiers</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>scancode</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>unicode</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( keycode:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a>, scancode:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [is_press=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [is_repeat=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [modifiers=Keyboard.modifier_state:<a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( unicode:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>, [is_press=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [is_repeat=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [modifiers=Keyboard.modifier_state:<a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a></td><td></td></tr>
<tr>
<td>is&#95;alt&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;control&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;os&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;printable()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;shift&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press( keycode:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release( keycode:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;repeat( keycode:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-PointerEvent"><h2>class PointerEvent</h2></a>

extends <a href="Standard/UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cancelled</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
When a touch event in progress is interrupted, a &lt;RELEASE&gt; event is sent with .cancelled==true. </td></tr>
<tr>
<td>delta</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is_consumed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>type</td><td><a href="Standard/Core-Library-API#enum-GlobalID">GlobalID</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>init( type:<a href="Standard/Core-Library-API#enum-GlobalID">GlobalID</a> )</td><td></td><td></td></tr>
<tr>
<td>init( type:<a href="Standard/Core-Library-API#enum-GlobalID">GlobalID</a>, position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, delta:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [cancelled=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>is&#95;drag&#95;move()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;drag&#95;start()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;drag&#95;stop()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;enter()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;leave()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;move()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press&#95;left()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press&#95;middle()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press&#95;right()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release&#95;left()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release&#95;middle()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release&#95;right()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;press( button_index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;release( button_index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator+( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>operator-( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScrollEvent"><h2>class ScrollEvent</h2></a>

extends <a href="Standard/UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>delta</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>density</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>in_progress</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
macOS: in_progress means that either the finger is still resting on the Magic Mouse/trackpad or that a "momentum scroll" is active. Either way scroll events are guaranteed to continue to be received until one where 'in_progress' is false. </td></tr>
<tr>
<td>is_consumed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_momentum</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_precise</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
True for Apple Magic Mouse and Trackpad, AKA supports gestures and momentum. If this is true then is_progress and is_momentum are valid (and vice versa). </td></tr>
<tr>
<td>refcount</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( delta:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, [is_precise=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [in_progress=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [is_momentum=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [density=1:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-ScrollRate"><h2>class ScrollRate</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>acceleration_x</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>acceleration_y</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>base_scale</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>delta</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>history_x</td><td><a href="Standard/Collection-Library-API#class-ListDataType">ScrollEvent[]</a></td><td></td></tr>
<tr>
<td>history_y</td><td><a href="Standard/Collection-Library-API#class-ListDataType">ScrollEvent[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( [base_scale=5.0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td></td><td></td></tr>
<tr>
<td>add( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
Returns the scaled or accelerated scroll-delta. </td></tr>
</table>


<a name="class-TextEvent"><h2>class TextEvent</h2></a>

extends <a href="Standard/UI-Library-API#class-Event">Event</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>character</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>is_consumed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>refcount</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>text</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( character:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>, [text=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( existing:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>release()</td><td></td><td></td></tr>
<tr>
<td>text()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Font.rogue
<a name="class-Font"><h2>class Font</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="Standard/UI-Library-API#class-Font">Font</a> )</td><td></td><td></td></tr>
<tr>
<td>init( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/Core-Library-API#class-String">String</a>, bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, [anchor=Anchor.CENTER:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/Core-Library-API#class-String">String</a>, container:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/Core-Library-API#class-String">String</a>, position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/Core-Library-API#class-String">String</a>, position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, anchor:<a href="Standard/Geometry-Library-API#class-Anchor-compound">Anchor</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/UI-Library-API#class-Text">Text</a> )</td><td></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>measure( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>measure( text:<a href="Standard/Core-Library-API#class-String">String</a>, [i1=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a>], [count=null:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a>] )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# HBox.rogue
<a name="class-HBox"><h2>class HBox</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-HBox">HBox</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>minimum&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>perform&#95;layout( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;child&#95;layout&#95;sizes( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UIGeneratedHBox"><h2>class UIGeneratedHBox</h2></a>

extends <a href="Standard/UI-Library-API#class-HBox">HBox</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-UIGeneratedHBox">UIGeneratedHBox</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
</table>


# HFlow.rogue
<a name="class-HFlow"><h2>class HFlow</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_cursor</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>layout_finished</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>line_height</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>max_width</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-HFlow">HFlow</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>minimum&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>on&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>perform&#95;layout( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;child&#95;layout&#95;sizes( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


# Keyboard.rogue
<a name="class-Keyboard-OBsingletonCB"><h2>class Keyboard [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>key_pressed</td><td><a href="Standard/Collection-Library-API#class-Logical">Logical[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clear&#95;pressed&#95;keys()</td><td></td><td>
Clears the key_pressed array - used when window focus is lost and regained </td></tr>
<tr>
<td>is&#95;alt&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;control&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;os&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;shift&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;key&#95;pressed( keycode:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>modifier&#95;state()</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
</table>


<a name="enum-Keycode"><h2>enum Keycode</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>UNDEFINED</td><td>0</td><td></td></tr>
<tr>
<td>LEFT_ARROW</td><td>1</td><td></td></tr>
<tr>
<td>UP_ARROW</td><td>2</td><td></td></tr>
<tr>
<td>RIGHT_ARROW</td><td>3</td><td></td></tr>
<tr>
<td>DOWN_ARROW</td><td>4</td><td></td></tr>
<tr>
<td>BACKSPACE</td><td>8</td><td></td></tr>
<tr>
<td>TAB</td><td>9</td><td></td></tr>
<tr>
<td>ENTER</td><td>10</td><td></td></tr>
<tr>
<td>CAPS_LOCK</td><td>11</td><td></td></tr>
<tr>
<td>LEFT_SHIFT</td><td>12</td><td></td></tr>
<tr>
<td>RIGHT_SHIFT</td><td>13</td><td></td></tr>
<tr>
<td>LEFT_CONTROL</td><td>14</td><td></td></tr>
<tr>
<td>RIGHT_CONTROL</td><td>15</td><td></td></tr>
<tr>
<td>LEFT_ALT</td><td>16</td><td></td></tr>
<tr>
<td>RIGHT_ALT</td><td>17</td><td></td></tr>
<tr>
<td>LEFT_OS</td><td>18</td><td></td></tr>
<tr>
<td>RIGHT_OS</td><td>19</td><td></td></tr>
<tr>
<td>FUNCTION</td><td>26</td><td></td></tr>
<tr>
<td>ESCAPE</td><td>27</td><td></td></tr>
<tr>
<td>SPACE</td><td>32</td><td></td></tr>
<tr>
<td>QUOTE</td><td>39</td><td>
AKA APOSTROPHE </td></tr>
<tr>
<td>COMMA</td><td>44</td><td></td></tr>
<tr>
<td>MINUS</td><td>45</td><td></td></tr>
<tr>
<td>PERIOD</td><td>46</td><td></td></tr>
<tr>
<td>SLASH</td><td>47</td><td></td></tr>
<tr>
<td>NUMBER_0</td><td>48</td><td></td></tr>
<tr>
<td>NUMBER_1</td><td>49</td><td></td></tr>
<tr>
<td>NUMBER_2</td><td>50</td><td></td></tr>
<tr>
<td>NUMBER_3</td><td>51</td><td></td></tr>
<tr>
<td>NUMBER_4</td><td>52</td><td></td></tr>
<tr>
<td>NUMBER_5</td><td>53</td><td></td></tr>
<tr>
<td>NUMBER_6</td><td>54</td><td></td></tr>
<tr>
<td>NUMBER_7</td><td>55</td><td></td></tr>
<tr>
<td>NUMBER_8</td><td>56</td><td></td></tr>
<tr>
<td>NUMBER_9</td><td>57</td><td></td></tr>
<tr>
<td>SEMICOLON</td><td>59</td><td></td></tr>
<tr>
<td>EQUALS</td><td>61</td><td></td></tr>
<tr>
<td>AT</td><td>64</td><td></td></tr>
<tr>
<td>A</td><td>65</td><td></td></tr>
<tr>
<td>B</td><td>66</td><td></td></tr>
<tr>
<td>C</td><td>67</td><td></td></tr>
<tr>
<td>D</td><td>68</td><td></td></tr>
<tr>
<td>E</td><td>69</td><td></td></tr>
<tr>
<td>F</td><td>70</td><td></td></tr>
<tr>
<td>G</td><td>71</td><td></td></tr>
<tr>
<td>H</td><td>72</td><td></td></tr>
<tr>
<td>I</td><td>73</td><td></td></tr>
<tr>
<td>J</td><td>74</td><td></td></tr>
<tr>
<td>K</td><td>75</td><td></td></tr>
<tr>
<td>L</td><td>76</td><td></td></tr>
<tr>
<td>M</td><td>77</td><td></td></tr>
<tr>
<td>N</td><td>78</td><td></td></tr>
<tr>
<td>O</td><td>79</td><td></td></tr>
<tr>
<td>P</td><td>80</td><td></td></tr>
<tr>
<td>Q</td><td>81</td><td></td></tr>
<tr>
<td>R</td><td>82</td><td></td></tr>
<tr>
<td>S</td><td>83</td><td></td></tr>
<tr>
<td>T</td><td>84</td><td></td></tr>
<tr>
<td>U</td><td>85</td><td></td></tr>
<tr>
<td>V</td><td>86</td><td></td></tr>
<tr>
<td>W</td><td>87</td><td></td></tr>
<tr>
<td>X</td><td>88</td><td></td></tr>
<tr>
<td>Y</td><td>89</td><td></td></tr>
<tr>
<td>Z</td><td>90</td><td></td></tr>
<tr>
<td>OPEN_BRACKET</td><td>91</td><td></td></tr>
<tr>
<td>BACKSLASH</td><td>92</td><td></td></tr>
<tr>
<td>CLOSE_BRACKET</td><td>93</td><td></td></tr>
<tr>
<td>BACKQUOTE</td><td>96</td><td>
AKA GRAVE </td></tr>
<tr>
<td>SYS_REQUEST</td><td>124</td><td></td></tr>
<tr>
<td>SCROLL_LOCK</td><td>125</td><td></td></tr>
<tr>
<td>BREAK</td><td>126</td><td></td></tr>
<tr>
<td>DELETE</td><td>127</td><td></td></tr>
<tr>
<td>INSERT</td><td>128</td><td></td></tr>
<tr>
<td>HOME</td><td>129</td><td></td></tr>
<tr>
<td>END</td><td>130</td><td></td></tr>
<tr>
<td>PAGE_UP</td><td>131</td><td></td></tr>
<tr>
<td>PAGE_DOWN</td><td>132</td><td></td></tr>
<tr>
<td>PRINT_SCREEN</td><td>133</td><td></td></tr>
<tr>
<td>PAUSE</td><td>134</td><td></td></tr>
<tr>
<td>NUMPAD_ENTER</td><td>140</td><td></td></tr>
<tr>
<td>NUMPAD_EQUALS</td><td>141</td><td></td></tr>
<tr>
<td>NUMPAD_PLUS</td><td>142</td><td></td></tr>
<tr>
<td>NUMPAD_MINUS</td><td>143</td><td></td></tr>
<tr>
<td>NUMPAD_TIMES</td><td>144</td><td></td></tr>
<tr>
<td>NUMPAD_DIVIDE</td><td>145</td><td></td></tr>
<tr>
<td>NUMPAD_COMMA</td><td>146</td><td></td></tr>
<tr>
<td>NUMPAD_PERIOD</td><td>147</td><td></td></tr>
<tr>
<td>NUMPAD_0</td><td>148</td><td></td></tr>
<tr>
<td>NUMPAD_1</td><td>149</td><td></td></tr>
<tr>
<td>NUMPAD_2</td><td>150</td><td></td></tr>
<tr>
<td>NUMPAD_3</td><td>151</td><td></td></tr>
<tr>
<td>NUMPAD_4</td><td>152</td><td></td></tr>
<tr>
<td>NUMPAD_5</td><td>153</td><td></td></tr>
<tr>
<td>NUMPAD_6</td><td>154</td><td></td></tr>
<tr>
<td>NUMPAD_7</td><td>155</td><td></td></tr>
<tr>
<td>NUMPAD_8</td><td>156</td><td></td></tr>
<tr>
<td>NUMPAD_9</td><td>157</td><td></td></tr>
<tr>
<td>NUMPAD_TAB</td><td>158</td><td></td></tr>
<tr>
<td>NUMPAD_BACKSPACE</td><td>159</td><td></td></tr>
<tr>
<td>NUMPAD_NUM_LOCK</td><td>160</td><td></td></tr>
<tr>
<td>F1</td><td>201</td><td></td></tr>
<tr>
<td>F2</td><td>202</td><td></td></tr>
<tr>
<td>F3</td><td>203</td><td></td></tr>
<tr>
<td>F4</td><td>204</td><td></td></tr>
<tr>
<td>F5</td><td>205</td><td></td></tr>
<tr>
<td>F6</td><td>206</td><td></td></tr>
<tr>
<td>F7</td><td>207</td><td></td></tr>
<tr>
<td>F8</td><td>208</td><td></td></tr>
<tr>
<td>F9</td><td>209</td><td></td></tr>
<tr>
<td>F10</td><td>210</td><td></td></tr>
<tr>
<td>F11</td><td>211</td><td></td></tr>
<tr>
<td>F12</td><td>212</td><td></td></tr>
<tr>
<td>F13</td><td>213</td><td></td></tr>
<tr>
<td>F14</td><td>214</td><td></td></tr>
<tr>
<td>F15</td><td>215</td><td></td></tr>
<tr>
<td>F16</td><td>216</td><td></td></tr>
<tr>
<td>F17</td><td>217</td><td></td></tr>
<tr>
<td>F18</td><td>218</td><td></td></tr>
<tr>
<td>F19</td><td>219</td><td></td></tr>
<tr>
<td>F20</td><td>220</td><td></td></tr>
<tr>
<td>F21</td><td>221</td><td></td></tr>
<tr>
<td>F22</td><td>222</td><td></td></tr>
<tr>
<td>F23</td><td>223</td><td></td></tr>
<tr>
<td>F24</td><td>224</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ListDataType">Keycode[]</a></td><td></td></tr>
<tr>
<td>shifted_keycode_to_unicode</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>unicode_to_keycode</td><td><a href="Standard/Collection-Library-API#class-ListDataType">Keycode[]</a></td><td></td></tr>
<tr>
<td>unicode_to_shift_state</td><td><a href="Standard/Collection-Library-API#class-Logical">Logical[]</a></td><td></td></tr>
<tr>
<td>unshifted_keycode_to_unicode</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/UI-Library-API#enum-Keycode">Keycode</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/UI-Library-API#enum-Keycode">Keycode</a></td><td></td></tr>
<tr>
<td>keycode&#95;to&#95;unicode( keycode:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a>, [is_shift_pressed=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( a:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a>, b:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>unicode&#95;to&#95;keycode( unicode:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td>(Keycode,Logical)</td><td>
keycode, is_shifted </td></tr>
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
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator+( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator-( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#enum-Keycode">Keycode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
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
</table>


<a name="enum-KeyModifier-OBbitflagsCB"><h2>enum KeyModifier [bitflags]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>LEFT_SHIFT</td><td>1</td><td></td></tr>
<tr>
<td>RIGHT_SHIFT</td><td>2</td><td></td></tr>
<tr>
<td>LEFT_CONTROL</td><td>4</td><td></td></tr>
<tr>
<td>RIGHT_CONTROL</td><td>8</td><td></td></tr>
<tr>
<td>LEFT_ALT</td><td>16</td><td></td></tr>
<tr>
<td>RIGHT_ALT</td><td>32</td><td></td></tr>
<tr>
<td>LEFT_OS</td><td>64</td><td></td></tr>
<tr>
<td>RIGHT_OS</td><td>128</td><td></td></tr>
<tr>
<td>CAPS_LOCK</td><td>256</td><td></td></tr>
<tr>
<td>NUM_LOCK</td><td>512</td><td></td></tr>
<tr>
<td>SCROLL_LOCK</td><td>1024</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ListDataType">KeyModifier[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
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
<td>alt()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>caps&#95;lock()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>control()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>left&#95;alt()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>left&#95;control()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>left&#95;os()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>left&#95;shift()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>num&#95;lock()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&amp;( flag:<a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a> )</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( flag:<a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a> )</td><td><a href="Standard/UI-Library-API#enum-KeyModifier-bitflags">KeyModifier</a></td><td></td></tr>
<tr>
<td>os()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>right&#95;alt()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>right&#95;control()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>right&#95;os()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>right&#95;shift()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>scroll&#95;lock()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set&#95;caps&#95;lock( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;left&#95;alt( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;left&#95;control( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;left&#95;os( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;left&#95;shift( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;num&#95;lock( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;right&#95;alt( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;right&#95;control( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;right&#95;os( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;right&#95;shift( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scroll&#95;lock( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>shift()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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
</table>


# Label.rogue
<a name="class-Label"><h2>class Label</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( content:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td></td><td></td></tr>
<tr>
<td>init( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Label">Label</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>set&#95;text( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;text( text:<a href="Standard/UI-Library-API#class-Text">Text</a> )</td><td></td><td></td></tr>
</table>


# LayoutMode.rogue
<a name="enum-LayoutMode"><h2>enum LayoutMode</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>EXPAND_TO_FILL</td><td>0</td><td></td></tr>
<tr>
<td>ASPECT_FIT</td><td>1</td><td></td></tr>
<tr>
<td>ASPECT_FILL</td><td>2</td><td></td></tr>
<tr>
<td>PROPORTIONAL</td><td>3</td><td></td></tr>
<tr>
<td>SHRINK_TO_FIT</td><td>4</td><td></td></tr>
<tr>
<td>FIXED_SIZE</td><td>5</td><td></td></tr>
<tr>
<td>PARAMETER</td><td>6</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ListDataType">LayoutMode[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a></td><td></td></tr>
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
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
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
</table>


<a name="class-LayoutModeXY-OBcompoundCB"><h2>class LayoutModeXY [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( x:<a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a>, y:<a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a> )</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>x</td><td><a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/UI-Library-API#enum-LayoutMode">LayoutMode</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;LayoutModeXY&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# MetaComponent.rogue
<a name="class-MetaComponent"><h2>class MetaComponent</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-MetaComponent">MetaComponent</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>is&#95;display&#95;component()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# Overlay.rogue
<a name="class-Overlay"><h2>class Overlay</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td>
proportional 0.0-1.0 </td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>scale</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Overlay">Overlay</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>perform&#95;layout( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;child&#95;layout&#95;sizes( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


# Pointer.rogue
<a name="class-Pointer-OBsingletonCB"><h2>class Pointer [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td>
of most recently active press (may be still active) </td></tr>
<tr>
<td>positions</td><td><a href="Standard/Collection-Library-API#class-ListDataType">XY[]</a></td><td>
of active presses </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>closest&#95;pointer&#95;index( pos:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>press&#95;count()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


# Text.rogue
<a name="class-Text"><h2>class Text</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>shrink_to_fit_text_x</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>shrink_to_fit_text_y</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>style</td><td><a href="Standard/UI-Library-API#class-TextStyle">TextStyle</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( [text=String():<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td></td><td></td></tr>
<tr>
<td>bg&#95;color()</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Text">Text</a></td><td></td></tr>
<tr>
<td>color()</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>display&#95;position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>find&#95;h&#95;split( max_width:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Real?</a></td><td></td></tr>
<tr>
<td>font()</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>is&#95;br()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;display&#95;component()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;space()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>minimum&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>set&#95;bg&#95;color( color:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;color( color:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;font( font:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Font?</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;value( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;text()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;text&#95;height()</td><td></td><td></td></tr>
<tr>
<td>shrink&#95;to&#95;fit&#95;text&#95;width()</td><td></td><td></td></tr>
<tr>
<td>split&#95;h( split_position:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, components:<a href="Standard/Collection-Library-API#class-ListDataType">Component[]</a>, component_i:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# TextBox.rogue
<a name="class-TextBox"><h2>class TextBox</h2></a>

extends <a href="Standard/UI-Library-API#class-HFlow">HFlow</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_cursor</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>layout_finished</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>line_height</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>max_width</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-TextBox">TextBox</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
</table>


# TextStyle.rogue
<a name="class-TextStyle"><h2>class TextStyle</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bg_color</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>color</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Font?</a></td><td></td></tr>
</table>


# UI.rogue
<a name="class-UI-OBsingletonCB"><h2>class UI [singleton]</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>default_font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>keyboard_focus</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>needs_layout</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>needs_redraw</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parameters</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>pointer_focus</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>snap_to_pixel_coordinates</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-UI-singleton">UI</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>drag&#95;threshold()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>filler()</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>font()</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( clip:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a> )</td><td></td><td></td></tr>
<tr>
<td>spacer( [w=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [h=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>update( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>update&#95;layout( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
</table>


# VBox.rogue
<a name="class-UIGeneratedVBox"><h2>class UIGeneratedVBox</h2></a>

extends <a href="Standard/UI-Library-API#class-VBox">VBox</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-UIGeneratedVBox">UIGeneratedVBox</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>operator/( rhs:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
</table>


<a name="class-VBox"><h2>class VBox</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-VBox">VBox</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>minimum&#95;layout&#95;size( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &limited )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>perform&#95;layout( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resolve&#95;child&#95;layout&#95;sizes( available_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
</table>


# VList.rogue
<a name="class-VList"><h2>class VList</h2></a>

extends <a href="Standard/UI-Library-API#class-VBox">VBox</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-VList">VList</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
</table>


# VScrollView.rogue
<a name="class-DragDelta-OBcompoundCB"><h2>class DragDelta [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( value:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, [time=System.execution_time:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/UI-Library-API#class-DragDelta-compound">DragDelta</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>time</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#class-DragDelta-compound">DragDelta</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;DragDelta&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-VScrollView"><h2>class VScrollView</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>active_scroll</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>allow_momentum_scroll</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>allow_overscroll</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>clamp_to_bounds</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>decay</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>drag_deltas</td><td><a href="Standard/Collection-Library-API#class-ListDataType">DragDelta[]</a></td><td></td></tr>
<tr>
<td>drag_pos</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>drag_start</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>drag_time</td><td><a href="Standard/Utility-Library-API#class-Timer">Timer</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is_dragging</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_pressed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>scroll_rate</td><td><a href="Standard/UI-Library-API#class-ScrollRate">ScrollRate</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>tracks_bottom</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>velocity</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bottom&#95;offset()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Result will be negative or zero. </td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-VScrollView">VScrollView</a></td><td></td></tr>
<tr>
<td>default&#95;scroll&#95;rate()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>left&#95;offset()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;layout()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;select( e_press:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a>, e_release:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td>
UIScrollView consumes any original press event in preparation for dragging. If a release comes without turning into a drag, this pair of press/release events should be dispatched to the appropriate subcomponent. </td></tr>
<tr>
<td>on&#95;select&#95;background( position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>right&#95;offset()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td>
Result will be negative or zero. </td></tr>
<tr>
<td>scroll&#95;position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>scroll( delta:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &clamp )</td><td></td><td></td></tr>
<tr>
<td>scroll&#95;to( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, [duration=0.5:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td></td><td></td></tr>
<tr>
<td>set&#95;scroll&#95;position( offset:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, &clamp )</td><td></td><td></td></tr>
<tr>
<td>top&#95;offset()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


# Widget.rogue
<a name="class-Widget"><h2>class Widget</h2></a>

extends <a href="Standard/UI-Library-API#class-Component">Component</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>actions</td><td><a href="Standard/Control-Library-API#class-Action">Action</a></td><td></td></tr>
<tr>
<td>alignment</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>anchor</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Anchor?</a></td><td></td></tr>
<tr>
<td>attributes</td><td><a href="Standard/Entity-Library-API#enum-Attributes-bitflags">Attributes</a></td><td></td></tr>
<tr>
<td>content_offset</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>first_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>font</td><td><a href="Standard/UI-Library-API#class-Font">Font</a></td><td></td></tr>
<tr>
<td>id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>next</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>on_select_callback</td><td>Function()</td><td></td></tr>
<tr>
<td>opacity</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>parent</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>properties</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>script</td><td><a href="Standard/Entity-Library-API#class-EntityScript">EntityScript</a></td><td></td></tr>
<tr>
<td>size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>structure_modified</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>widget_state</td><td><a href="Standard/UI-Library-API#enum-WidgetState">WidgetState</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( component:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td></td><td></td></tr>
<tr>
<td>init( label:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( label:<a href="Standard/UI-Library-API#class-Text">Text</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/UI-Library-API#class-Widget">Widget</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>handle&#95;select()</td><td></td><td></td></tr>
<tr>
<td>is&#95;disabled()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;idle()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pressed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;targeted()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;select()</td><td></td><td></td></tr>
<tr>
<td>on( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>release&#95;pointer&#95;focus()</td><td></td><td></td></tr>
<tr>
<td>set&#95;disabled( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;is&#95;visible( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;label( component:<a href="Standard/UI-Library-API#class-Component">Component</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;label( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;on&#95;select( on_select_callback:Function() )</td><td></td><td></td></tr>
</table>


<a name="enum-WidgetState"><h2>enum WidgetState</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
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
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ListDataType">WidgetState[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/UI-Library-API#enum-WidgetState">WidgetState</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/UI-Library-API#enum-WidgetState">WidgetState</a></td><td></td></tr>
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
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/UI-Library-API#enum-WidgetState">WidgetState</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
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
</table>


