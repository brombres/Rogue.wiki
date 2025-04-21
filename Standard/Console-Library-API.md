# ANSIBitmap.rogue
<a name="class-ANSIBitmap"><h2>class ANSIBitmap</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>height</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>pixels</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( source:<a href="Standard/Graphics-Library-API#class-Bitmap">Bitmap</a>, &dither )</td><td></td><td></td></tr>
<tr>
<td>display()</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;TextCanvas&gt;&gt;( [bg=CharacterStyle.BG_DEFAULT:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
</table>


# ANSIColor.rogue
<a name="class-ANSIColor-OBcompoundCB"><h2>class ANSIColor [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( color:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, [mode=ANSIColorMode.COLOR_240:<a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a>] )</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>create( index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, color:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>color</td><td><a href="Standard/Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ANSIColor&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-ANSIColorLookup-OBsingletonCB"><h2>class ANSIColorLookup [singleton]</h2></a>

extends <a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native1</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>color_mode</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( color_mode:<a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a> )</td><td></td><td>
color_mode <br>&nbsp;&nbsp;COLOR&#95;240, COLOR&#95;16, GRAY&#95;24, or GRAY&#95;4<br></td></tr>
<tr>
<td>configure( color_mode:<a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ANSIColorLookupColor---OBsingletonCB"><h2>class ANSIColorLookupColor16 [singleton]</h2></a>

extends <a href="Standard/Console-Library-API#class-ANSIColorLookup-singleton">ANSIColorLookup</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native1</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>color_mode</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
</table>


<a name="class-ANSIColorLookupColor----OBsingletonCB"><h2>class ANSIColorLookupColor240 [singleton]</h2></a>

extends <a href="Standard/Console-Library-API#class-ANSIColorLookup-singleton">ANSIColorLookup</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native1</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>color_mode</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
</table>


<a name="class-ANSIColorLookupGray---OBsingletonCB"><h2>class ANSIColorLookupGray24 [singleton]</h2></a>

extends <a href="Standard/Console-Library-API#class-ANSIColorLookup-singleton">ANSIColorLookup</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native1</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>color_mode</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
</table>


<a name="class-ANSIColorLookupGray--OBsingletonCB"><h2>class ANSIColorLookupGray4 [singleton]</h2></a>

extends <a href="Standard/Console-Library-API#class-ANSIColorLookup-singleton">ANSIColorLookup</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native1</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>color_mode</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>is_borrowed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
</table>


<a name="enum-ANSIColorMode"><h2>enum ANSIColorMode</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>UNDEFINED</td><td>-1</td><td></td></tr>
<tr>
<td>COLOR_240</td><td>0</td><td></td></tr>
<tr>
<td>COLOR_16</td><td>1</td><td></td></tr>
<tr>
<td>GRAY_24</td><td>2</td><td></td></tr>
<tr>
<td>GRAY_4</td><td>3</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ANSIColorMode">ANSIColorMode[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a></td><td></td></tr>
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
<td>operator==( other:<a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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


<a name="class-ANSIColors-OBsingletonCB"><h2>class ANSIColors [singleton]</h2></a>

extends <a href="Standard/Collection-Library-API#class-ANSIColor">ANSIColor[]</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native90</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>BLACK</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>BLUE</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>capacity</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>CYAN</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_BLUE</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_CYAN</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_GRAY</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_GREEN</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_PURPLE</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_RED</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>DARK_YELLOW</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>element_size</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>element_type</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td>
Used by native code to determine sizeof($DataType) </td></tr>
<tr>
<td>GREEN</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>is_borrowed</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ref_array</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>LIGHT_GRAY</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>PURPLE</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>RED</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>WHITE</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>YELLOW</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
</table>


# ANSIRGB.rogue
<a name="class-ANSIRGB-OBcompoundCB"><h2>class ANSIRGB [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( color:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>create( red:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, green:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, blue:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>blue</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>green</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>red</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator&#42;( value:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a> )</td><td><a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a> )</td><td><a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-ANSIRGB-compound">ANSIRGB</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ANSIRGB&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;ANSIColor&gt;&gt;( &c240, &c16, &g24, &g4 )</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;ANSIColor&gt;&gt;( [mode=ANSIColorMode.COLOR_240:<a href="Standard/Console-Library-API#enum-ANSIColorMode">ANSIColorMode</a>] )</td><td><a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# CommandLineParser.rogue
<a name="class-CommandLineParser"><h2>class CommandLineParser</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>allow_batching</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Allows -abc to represent -a -b -c </td></tr>
<tr>
<td>arg</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>arg_reader</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;String&gt;&gt;</a></td><td></td></tr>
<tr>
<td>command</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>cur_group</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>ddash_disables</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Allows -- to turn off further option parsing </td></tr>
<tr>
<td>defaults</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>handlers</td><td><a href="Standard/Collection-Library-API#class-TableKeyTypeValueType">[String:(Function(CommandLineParser))]</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>options</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>unknown_handler</td><td>Function(CommandLineParser)</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>alias( from_name:<a href="Standard/Core-Library-API#class-String">String</a>, to_name:<a href="Standard/Core-Library-API#class-String">String</a>, &require_value )</td><td></td><td></td></tr>
<tr>
<td>group( new_group_option:<a href="Standard/Core-Library-API#class-String">String</a>, [new_group_name=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td></td><td>
Changes the group that subsequent args are collected under </td></tr>
<tr>
<td>on&#95;unknown( unknown_handler:Function(CommandLineParser) )</td><td></td><td></td></tr>
<tr>
<td>on&#95;unknown( usage_callback:Function() )</td><td></td><td></td></tr>
<tr>
<td>option( name:<a href="Standard/Core-Library-API#class-String">String</a>, &require_value, &optional, &multi, [default=null:<a href="Standard/Core-Library-API#class-Variant-compound">Variant</a>], &alias=null, &aliases=null )</td><td></td><td></td></tr>
<tr>
<td>option( name:<a href="Standard/Core-Library-API#class-String">String</a>, handler:Function(CommandLineParser), &alias=null, &aliases=null, &require_value )</td><td></td><td></td></tr>
<tr>
<td>parse( args:<a href="Standard/Collection-Library-API#class-String">String[]</a> )</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
</table>


<a name="class-UnexpectedValueError"><h2>class UnexpectedValueError</h2></a>

extends <a href="Standard/Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Standard/Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-UnrecognizedOptionError"><h2>class UnrecognizedOptionError</h2></a>

extends <a href="Standard/Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Standard/Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ValueExpectedError"><h2>class ValueExpectedError</h2></a>

extends <a href="Standard/Core-Library-API#class-Error">Error</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>message</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>name</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>stack_trace</td><td><a href="Standard/Core-Library-API#class-StackTrace">StackTrace</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# Console.rogue
<a name="class-Console-OBsingletonCB"><h2>class Console [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>, <a href="Standard/IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="Standard/IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native32</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>cursor</td><td><a href="Standard/Console-Library-API#class-ConsoleCursor-compound">ConsoleCursor</a></td><td></td></tr>
<tr>
<td>decode_utf8</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>force_input_blocking</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Set to true to force input blocking in Immediate Mode (can set to false after input). In Standard Mode input blocking is always used. </td></tr>
<tr>
<td>immediate_mode</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Set to 'true' to turn off echo and line buffering and to turn on mouse events </td></tr>
<tr>
<td>input_buffer</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>is_end_of_input</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Can be set after has_another() returns false in standard line-buffered input mode. Call reset_input to re-enable input. </td></tr>
<tr>
<td>mode</td><td><a href="Standard/Console-Library-API#class-ConsoleMode">ConsoleMode</a></td><td>
StandardConsoleMode || ImmediateConsoleMode </td></tr>
<tr>
<td>next_input_character</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>output_buffer</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>windows_in_quick_edit_mode</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>clear( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>clear&#95;to&#95;eol( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>error()</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another&#95;event()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>input( [prompt=null:<a href="Standard/Core-Library-API#class-String">String</a>] )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
Returns null on End-Of-Input </td></tr>
<tr>
<td>mode()</td><td><a href="Standard/Console-Library-API#class-ConsoleMode">ConsoleMode</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Console-Library-API#class-Console-singleton">Console</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read&#95;line()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Character">Character[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>reset&#95;input()</td><td></td><td>
Allows stdin to be read again after a CTRL+D </td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;cursor( position:(x:Int,y:Int), [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set&#95;cursor( x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set&#95;immediate&#95;mode( setting:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td>
setting==true: turn off echo and line buffer, turn on mouse events. <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Must call has&#95;another&#95;event / read&#95;event / peek&#95;event<br></td></tr>
<tr>
<td>set&#95;indent( new_indent:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Character[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Character">Character[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>width()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# ConsoleCursor.rogue
<a name="class-ConsoleCursor-OBcompoundCB"><h2>class ConsoleCursor [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
API <br>&nbsp;&nbsp;Console.cursor = (x,y)  # Defined in Console.set&#95;cursor(), (0,0) is top-left<br>&nbsp;&nbsp;Console.cursor-&gt;XY   # (0,0) is top-left<br>&nbsp;&nbsp;Console.cursor.position-&gt;XY  # Same as above<br>&nbsp;&nbsp;Console.cursor += (delta&#95;x,delta&#95;y)<br>&nbsp;&nbsp;Console.cursor.save&#95;position<br>&nbsp;&nbsp;Console.cursor.restore&#95;position<br>&nbsp;&nbsp;Console.cursor.hide<br>&nbsp;&nbsp;Console.cursor.show<br>
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>cursor_hidden</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hide( [setting=true:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>operator+=( delta:(x:Int,y:Int), [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-ConsoleCursor-compound">ConsoleCursor</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>restore&#95;position( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>save&#95;position( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>show( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ConsoleCursor&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XY&gt;&gt;()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>x()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


# ConsoleErrorPrinter.rogue
<a name="class-ConsoleErrorPrinter"><h2>class ConsoleErrorPrinter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="Standard/IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>output_buffer</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;indent( new_indent:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# ConsoleEvent.rogue
<a name="class-ConsoleEvent-OBcompoundCB"><h2>class ConsoleEvent [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( type:<a href="Standard/Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a>, x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>type</td><td><a href="Standard/Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
<tr>
<td>x</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>y</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>is&#95;character()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pointer&#95;press()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pointer&#95;press&#95;left()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pointer&#95;press&#95;right()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pointer&#95;release()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;scroll&#95;down()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;scroll&#95;up()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ConsoleEvent&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>unicode()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


<a name="enum-ConsoleEventType"><h2>enum ConsoleEventType</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>CHARACTER</td><td>0</td><td></td></tr>
<tr>
<td>POINTER_PRESS_LEFT</td><td>1</td><td></td></tr>
<tr>
<td>POINTER_PRESS_RIGHT</td><td>2</td><td></td></tr>
<tr>
<td>POINTER_RELEASE</td><td>3</td><td></td></tr>
<tr>
<td>POINTER_MOVE</td><td>4</td><td></td></tr>
<tr>
<td>SCROLL_UP</td><td>5</td><td></td></tr>
<tr>
<td>SCROLL_DOWN</td><td>6</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-ConsoleEventType">ConsoleEventType[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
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
<td>operator==( other:<a href="Standard/Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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


<a name="enum-UnixConsoleMouseEventType"><h2>enum UnixConsoleMouseEventType</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>PRESS_LEFT</td><td>32</td><td></td></tr>
<tr>
<td>PRESS_RIGHT</td><td>34</td><td></td></tr>
<tr>
<td>RELEASE</td><td>35</td><td></td></tr>
<tr>
<td>DRAG_LEFT</td><td>64</td><td></td></tr>
<tr>
<td>DRAG_RIGHT</td><td>66</td><td></td></tr>
<tr>
<td>MOVE</td><td>67</td><td></td></tr>
<tr>
<td>SCROLL_UP</td><td>96</td><td></td></tr>
<tr>
<td>SCROLL_DOWN</td><td>97</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Standard/Collection-Library-API#class-UnixConsoleMouseEventType">UnixConsoleMouseEventType[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a></td><td></td></tr>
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
<td>operator==( other:<a href="Standard/Console-Library-API#enum-UnixConsoleMouseEventType">UnixConsoleMouseEventType</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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


# ConsoleMode.rogue
<a name="class-ConsoleMode"><h2>class ConsoleMode</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>configured_on_exit</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another&#95;event()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>init&#95;object()</td><td></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
</table>


<a name="class-ImmediateConsoleMode"><h2>class ImmediateConsoleMode</h2></a>

extends <a href="Standard/Console-Library-API#class-ConsoleMode">ConsoleMode</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>decode_utf8</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>events</td><td><a href="Standard/Collection-Library-API#class-ConsoleEvent">ConsoleEvent[]</a></td><td>
All keyboard and mouse events get turned into ConsoleEvents and queued here </td></tr>
<tr>
<td>windows_button_state</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>windows_last_press_type</td><td><a href="Standard/Console-Library-API#enum-ConsoleEventType">ConsoleEventType</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td>
Turn off blocking and line buffering </td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Only reports on character input events, ignoring pointer events. Use has_another_event() instead to check for either kind of event. </td></tr>
<tr>
<td>has&#95;another&#95;event()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
</table>


<a name="class-StandardConsoleMode"><h2>class StandardConsoleMode</h2></a>

extends <a href="Standard/Console-Library-API#class-ConsoleMode">ConsoleMode</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>next_input_character</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>has&#95;another&#95;event()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>peek&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>read&#95;event()</td><td><a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a></td><td></td></tr>
</table>


<a name="class-WindowsInputRecord-OBcompoundCB"><h2>class WindowsInputRecord [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native54</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native55</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native56</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native57</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native58</td><td>RogueCNativeProperty</td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-WindowsInputRecord-compound">WindowsInputRecord</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;WindowsInputRecord&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# ConsoleStyle.rogue
<a name="class-ConsoleStyle-OBsingletonCB"><h2>class ConsoleStyle [singleton]</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
USAGE <br>&nbsp;&nbsp;ConsoleStyle.set&lt;&lt;FG&#95;WHITE&gt;&gt;<br>&nbsp;&nbsp;ConsoleStyle.set&lt;&lt;BG&#95;RED&gt;&gt;<br>&nbsp;&nbsp;println "Hello World!"<br>&nbsp;&nbsp;ConsoleStyle.set&lt;&lt;RESET&gt;&gt;<br><br>OR <br>&nbsp;&nbsp;ConsoleStyle.set( ConsoleStyle.FG&#95;WHITE )<br>&nbsp;&nbsp;...<br>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>BG_BLACK</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_BLUE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_CYAN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_DARK_GRAY</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_DEFAULT</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_GREEN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_BLUE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_CYAN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_GRAY</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_GREEN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_MAGENTA</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_RED</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_LIGHT_YELLOW</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_MAGENTA</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_RED</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_WHITE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BG_YELLOW</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BLINK</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BLINK_OFF</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BOLD</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>BOLD_OFF</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>DIM</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>DIM_OFF</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_BLACK</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_BLUE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_CYAN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_DARK_GRAY</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_DEFAULT</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_GREEN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_BLUE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_CYAN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_GRAY</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_GREEN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_MAGENTA</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_RED</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_LIGHT_YELLOW</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_MAGENTA</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_RED</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_WHITE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>FG_YELLOW</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>HIDDEN</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>HIDDEN_OFF</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>INVERSE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>INVERSE_OFF</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>RESET</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>UNDERLINE</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>UNDERLINE_OFF</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bg&#95;color( bg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
24-bit truecolor mode </td></tr>
<tr>
<td>bg&#95;color( index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
256 color mode; index is 0..255 </td></tr>
<tr>
<td>colors( fg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>fg&#95;color( fg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
24-bit truecolor mode </td></tr>
<tr>
<td>fg&#95;color( index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
256 color mode; index is 0..255 </td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>reset( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set( code:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>set&lt;&lt;$CODE&gt;&gt;( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td></td></tr>
<tr>
<td>string( code:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
Returns the full escape sequence activating the given code. Example: println ConsoleStyle.string(ConsoleStyle.BG_BLUE) </td></tr>
</table>


# ConsoleUI.rogue
<a name="class-ConsoleUI"><h2>class ConsoleUI</h2></a>

extends <a href="Standard/UI-Library-API#class-UI-singleton">UI</a>


### Description
bold_font      : ConsoleUIFont inverse_font   : ConsoleUIFont underline_font : ConsoleUIFont 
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
<td>button_pressed</td><td><a href="Standard/Collection-Library-API#class-Logical">Logical[]</a></td><td></td></tr>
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
<td>is_running</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>keep_active_timer</td><td><a href="Standard/Utility-Library-API#class-Timer">Timer</a></td><td></td></tr>
<tr>
<td>keyboard_focus</td><td><a href="Standard/UI-Library-API#class-Component">Component</a></td><td></td></tr>
<tr>
<td>last_child</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>layout_mode</td><td><a href="Standard/UI-Library-API#class-LayoutModeXY-compound">LayoutModeXY</a></td><td></td></tr>
<tr>
<td>layout_size</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>max_event_window_ms</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>max_events_processed</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>mouse_position</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">XY?</a></td><td></td></tr>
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
<td>update_timeout</td><td><a href="Standard/Utility-Library-API#class-Timer">Timer</a></td><td></td></tr>
<tr>
<td>weight</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Console-Library-API#class-ConsoleUI">ConsoleUI</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td><a href="Standard/Entity-Library-API#class-Entity">Entity</a></td><td></td></tr>
<tr>
<td>dispatch&#95;on&#95;visit&lt;&lt;$VisitorType&gt;&gt;( visitor:$VisitorType )</td><td></td><td></td></tr>
<tr>
<td>drag&#95;threshold()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>draw()</td><td></td><td></td></tr>
<tr>
<td>font()</td><td><a href="Standard/Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-KeyEvent">KeyEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-PointerEvent">PointerEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-ScrollEvent">ScrollEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( e:<a href="Standard/UI-Library-API#class-TextEvent">TextEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>handle( type:<a href="Standard/Core-Library-API#enum-GlobalID">GlobalID</a>, index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, e:<a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a> )</td><td></td><td>
Only called when e is a pointer or scroll event </td></tr>
<tr>
<td>init&#95;object()</td><td></td><td>
if (not bold_font) <br>&nbsp;&nbsp;bold&#95;font = default&#95;font.cloned.[ bold=true ]<br>&nbsp;&nbsp;inverse&#95;font = default&#95;font.cloned.[ inverse=true ]<br>&nbsp;&nbsp;underline&#95;font = default&#95;font.cloned.[ underline=true ]<br>endIf </td></tr>
<tr>
<td>keep&#95;active( seconds:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;draw()</td><td></td><td></td></tr>
<tr>
<td>on&#95;resize()</td><td></td><td></td></tr>
<tr>
<td>on&#95;update()</td><td></td><td></td></tr>
<tr>
<td>run()</td><td></td><td></td></tr>
<tr>
<td>send&#95;release&#95;event( index:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, event:<a href="Standard/Console-Library-API#class-ConsoleEvent-compound">ConsoleEvent</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( clip:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a> )</td><td></td><td></td></tr>
</table>


# ConsoleUICanvas.rogue
<a name="class-ConsoleUICanvas-OBsingletonCB"><h2>class ConsoleUICanvas [singleton]</h2></a>

extends <a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a>


### Description
All console UI drawing commands should draw characters to this singleon. 
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>autoscroll</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Standard/Collection-Library-API#class-StyledCharacter">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>builder</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a></td><td></td></tr>
<tr>
<td>cursor</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>displayed</td><td><a href="Standard/Collection-Library-API#class-StyledCharacter">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>style</td><td><a href="Standard/Console-Library-API#class-CurrentCharacterStyle">CurrentCharacterStyle</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


# ConsoleUIFont.rogue
<a name="class-ConsoleUIFont-OBsingletonCB"><h2>class ConsoleUIFont [singleton]</h2></a>

extends <a href="Standard/UI-Library-API#class-Font">Font</a>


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
<td>init()</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Console-Library-API#class-ConsoleUIFont-singleton">ConsoleUIFont</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/Core-Library-API#class-String">String</a>, position:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Standard/UI-Library-API#class-Text">Text</a> )</td><td></td><td></td></tr>
<tr>
<td>height()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>measure( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


# TextCanvas.rogue
<a name="class-CharacterStyle-OBcompoundCB"><h2>class CharacterStyle [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bg_colors</td><td><a href="Standard/Collection-Library-API#class-Int">Int[]</a></td><td></td></tr>
<tr>
<td>fg_colors</td><td><a href="Standard/Collection-Library-API#class-Int">Int[]</a></td><td></td></tr>
<tr>
<td>is_truecolor_supported</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( flags:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [fg=Color(0):<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>], [bg=Color(0):<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bg</td><td><a href="Standard/Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>fg</td><td><a href="Standard/Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>flags</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>apply( new_style:<a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a>, [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>bg( bg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>bg( color:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>colors( fg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>fg( color:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>fg( fg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>operator+( flag:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>operator-( flag:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;CharacterStyle&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-CurrentCharacterStyle"><h2>class CurrentCharacterStyle</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>current</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>bg&#95;black()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;blue()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;cyan()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;dark&#95;gray()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;default()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;green()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;blue()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;cyan()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;gray()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;green()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;magenta()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;red()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;light&#95;yellow()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;magenta()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;red()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;white()</td><td></td><td></td></tr>
<tr>
<td>bg&#95;yellow()</td><td></td><td></td></tr>
<tr>
<td>bg( color:<a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a> )</td><td></td><td></td></tr>
<tr>
<td>bg( color:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>bg( color:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>blink()</td><td></td><td></td></tr>
<tr>
<td>blink&#95;off()</td><td></td><td></td></tr>
<tr>
<td>bold()</td><td></td><td></td></tr>
<tr>
<td>bold&#95;off()</td><td></td><td></td></tr>
<tr>
<td>clear()</td><td></td><td></td></tr>
<tr>
<td>colors( fg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>dim()</td><td></td><td></td></tr>
<tr>
<td>dim&#95;off()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;black()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;blue()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;cyan()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;dark&#95;gray()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;default()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;green()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;blue()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;cyan()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;gray()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;green()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;magenta()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;red()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;light&#95;yellow()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;magenta()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;red()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;white()</td><td></td><td></td></tr>
<tr>
<td>fg&#95;yellow()</td><td></td><td></td></tr>
<tr>
<td>fg( color:<a href="Standard/Console-Library-API#class-ANSIColor-compound">ANSIColor</a> )</td><td></td><td></td></tr>
<tr>
<td>fg( color:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>fg( color:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>hidden()</td><td></td><td></td></tr>
<tr>
<td>hidden&#95;off()</td><td></td><td></td></tr>
<tr>
<td>inverse()</td><td></td><td></td></tr>
<tr>
<td>inverse&#95;off()</td><td></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>underline()</td><td></td><td></td></tr>
<tr>
<td>underline&#95;off()</td><td></td><td></td></tr>
</table>


<a name="class-StyledCharacter-OBcompoundCB"><h2>class StyledCharacter [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [value=' ':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>], [style=CharacterStyle.NONE:<a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a>] )</td><td><a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>, color:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, [fg=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [bg=false:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>, fg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a>, bg:<a href="Standard/Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>style</td><td><a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;StyledCharacter&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-TextCanvas"><h2>class TextCanvas</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-PrintWriter-OBaspectCB">PrintWriter</a>, <a href="Standard/IO-Library-API#class-BufferedPrintWriterOAOA$bufferCACA-OBaspectCB">BufferedPrintWriter<<$buffer>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>autoscroll</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Standard/Collection-Library-API#class-StyledCharacter">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>builder</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>clip</td><td><a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a></td><td></td></tr>
<tr>
<td>cursor</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>displayed</td><td><a href="Standard/Collection-Library-API#class-StyledCharacter">StyledCharacter[]</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>style</td><td><a href="Standard/Console-Library-API#class-CurrentCharacterStyle">CurrentCharacterStyle</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( content:<a href="Standard/Core-Library-API#class-String">String</a>, width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>init( lines:<a href="Standard/Collection-Library-API#class-String">String[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [fill=' ':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, buffer:<a href="Standard/Collection-Library-API#class-StyledCharacter">StyledCharacter[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, content:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, fill:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>clear( [fill=' ':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>] )</td><td></td><td></td></tr>
<tr>
<td>clear( fill:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>crop( left:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>crop( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>display( [output=Global:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a>] )</td><td></td><td>
Prints to the standard output or a specified PrintWriter. </td></tr>
<tr>
<td>display( x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
(0,0) is the top-left corner of the console </td></tr>
<tr>
<td>display( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, ch:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td>
Pattern: "ABCDEFGHI" where: <br>&nbsp;&nbsp;ABC<br>&nbsp;&nbsp;D F<br>&nbsp;&nbsp;GHI<br>Example: <br>&nbsp;&nbsp;ABBBBC<br>&nbsp;&nbsp;D    F<br>&nbsp;&nbsp;D    F<br>&nbsp;&nbsp;GHHHHI<br></td></tr>
<tr>
<td>draw( characters:<a href="Standard/Collection-Library-API#class-StyledCharacter">StyledCharacter[]</a>, width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [position=XY.zero:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( src:<a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a>, x:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( src:<a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a>, xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( text_image:<a href="Standard/Core-Library-API#class-String">String</a>, width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [position=XY.zero:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw&#95;frame( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, &thick )</td><td></td><td>
Draws a box-character frame, e.g.: ┌───────┐ ┏━━━━━━┓ │Default│ ┃&amp;thick┃ │(thin) │ ┗━━━━━━┛ └───────┘ </td></tr>
<tr>
<td>expand( left:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>expand( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, ch:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a>, pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td>
Pattern: "ABCDEFGHI" where: <br>&nbsp;&nbsp;ABC<br>&nbsp;&nbsp;DEF<br>&nbsp;&nbsp;GHI<br>Example: <br>&nbsp;&nbsp;ABBBBC<br>&nbsp;&nbsp;DEEEEF<br>&nbsp;&nbsp;DEEEEF<br>&nbsp;&nbsp;GHHHHI<br></td></tr>
<tr>
<td>fill( ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( ch:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( pattern:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>flipped( &h, &v )</td><td><a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>flush( buffer:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>get( i:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, j:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>get( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a></td><td></td></tr>
<tr>
<td>indent()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>invalidate()</td><td></td><td></td></tr>
<tr>
<td>invalidate( bounds:<a href="Standard/Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>pixellated( [style=CharacterStyle.NONE:<a href="Standard/Console-Library-API#class-CharacterStyle-compound">CharacterStyle</a>] )</td><td><a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a></td><td>
"Pixellates" non-space characters in this TextCanvas into quarter block characters. The height of the resulting TextCanvas is half what it originally was. See also: Console/ANSIBitmap.rogue <br><br>Example: <br>&nbsp;&nbsp;uses Console/TextCanvas<br>&nbsp;&nbsp;local st = @|######<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#     #   ####    ####   #    #  ######<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#     #  #    #  #    #  #    #  #<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|######   #    #  #       #    #  #####<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#   #    #    #  #  ###  #    #  #<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#    #   #    #  #    #  #    #  #<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|#     #   ####    ####    ####   ######<br><br>&nbsp;&nbsp;println TextCanvas( st.split('\n') ).pixellated<br><br>Output: <br><br>&nbsp;&nbsp;█▀▀▀▀▀▄   ▄▄▄▄    ▄▄▄▄   ▄    ▄  ▄▄▄▄▄▄<br>&nbsp;&nbsp;█▄▄▄▄▄▀  █    █  █    ▀  █    █  █▄▄▄▄<br>&nbsp;&nbsp;█   ▀▄   █    █  █  ▀▀█  █    █  █<br>&nbsp;&nbsp;▀     ▀   ▀▀▀▀    ▀▀▀▀    ▀▀▀▀   ▀▀▀▀▀▀<br></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>print( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>println()</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Object">Object</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-Real64-primitive">Real64</a>, decimal_places:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>println( value:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_size:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_width:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, new_height:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>rotated&#95;180()</td><td><a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>rotated&#95;90( &cw, &ccw )</td><td><a href="Standard/Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>set( i:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, j:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>set( i:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, j:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, ch:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>set( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, ch:<a href="Standard/Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>set( xy:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a>, ch:<a href="Standard/Console-Library-API#class-StyledCharacter-compound">StyledCharacter</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;clip( new_clip:<a href="Standard/Core-Library-API#class-OptionalDataType-compound">Box?</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;cursor( new_pos:<a href="Standard/Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;indent( new_indent:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>shift( dx:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, dy:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [fill_ch=' ':<a href="Standard/Core-Library-API#class-Character-primitive">Character</a>] )</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Standard/Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>style()</td><td><a href="Standard/Console-Library-API#class-CurrentCharacterStyle">CurrentCharacterStyle</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


