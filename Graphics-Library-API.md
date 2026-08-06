# Bitmap.rogue
<a name="class-AlphaBitmapBlitFn"><h2>class AlphaBitmapBlitFn</h2></a>

extends <a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, src_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-AlphaFillBitmapBlitFn"><h2>class AlphaFillBitmapBlitFn</h2></a>

extends <a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>color</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, src_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Bitmap"><h2>class Bitmap</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>transparent_checkerboard_evens</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>transparent_checkerboard_odds</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>create( existing:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, subset:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>create( width:<a href="Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode&#95;bmp( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode&#95;heic( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode&#95;jpeg( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode&#95;png( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode&#95;webp( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>detect&#95;string( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a>, index:<a href="Core-Library-API#class-Int-primitive">Int</a>, string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>encode&#95;data( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a>, [width=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Creates a bitmap that uses the raw bytes as pixel values so that a chunk of data can be saved as a PNG or other lossless format. Use decode_data[] to reverse the process. <br><br>Every three bytes is stored as an R,G,B value with an alpha of 255 (1.0). We can't reliably use the alpha byte as storage because various graphics routines will fuss with alpha values in one way or another. Examples include premultiplying RGBxA upon loading and using 7-bit alpha instead of 8-bit alpha. </td></tr>
<tr>
<td>load( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is_premultiplied_alpha</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pixels</td><td><a href="Collection-Library-API#class-ListDataType">Color[]</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-XY-compound">XY</a>, [color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-XY-compound">XY</a>, pixels:<a href="Collection-Library-API#class-ListDataType">Color[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, pixels:<a href="Collection-Library-API#class-ListDataType">Color[]</a> )</td><td></td><td></td></tr>
<tr>
<td>add&#95;rows( rows:<a href="Core-Library-API#class-Int-primitive">Int</a>, [color=0:<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>all&#95;pixels&#95;are&#95;transparent( [bounds=null:<a href="Core-Library-API#class-OptionalDataType-compound">Box?</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>blit( bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, [dest_position=XY(0,0):<a href="Geometry-Library-API#class-XY-compound">XY</a>], [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, x:<a href="Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Core-Library-API#class-Int-primitive">Int</a>, [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, [pos=XY(0,0):<a href="Geometry-Library-API#class-XY-compound">XY</a>], [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, x:<a href="Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Core-Library-API#class-Int-primitive">Int</a>, [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>clear( [color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>convert&#95;gray&#95;to&#95;alpha()</td><td></td><td></td></tr>
<tr>
<td>crop( delta:<a href="Core-Library-API#class-Int-primitive">Int</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>crop( left:<a href="Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Core-Library-API#class-Int-primitive">Int</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>crop( new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>crop( subset_bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>cropped( delta:<a href="Core-Library-API#class-Int-primitive">Int</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>cropped( left:<a href="Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Core-Library-API#class-Int-primitive">Int</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>cropped( new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode&#95;data( [start_x=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], [start_y=0:<a href="Core-Library-API#class-Int-primitive">Int</a>], [byte_count=-1:<a href="Core-Library-API#class-Int-primitive">Int</a>], [bytes=Byte[]:<a href="Collection-Library-API#class-Byte">Byte[]</a>] )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td>
See encode_data() </td></tr>
<tr>
<td>draw( box:<a href="Geometry-Library-API#class-Box-compound">Box</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( box:<a href="Geometry-Library-API#class-Box-compound">Box</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, channel_mask:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( line:<a href="Geometry-Library-API#class-Line-compound">Line</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, [thickness=1:<a href="Core-Library-API#class-Real-primitive">Real</a>] )</td><td></td><td></td></tr>
<tr>
<td>expand&#95;to&#95;power&#95;of&#95;2()</td><td></td><td></td></tr>
<tr>
<td>expand( delta:<a href="Core-Library-API#class-Int-primitive">Int</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>expand( left:<a href="Core-Library-API#class-Int-primitive">Int</a>, top:<a href="Core-Library-API#class-Int-primitive">Int</a>, right:<a href="Core-Library-API#class-Int-primitive">Int</a>, bottom:<a href="Core-Library-API#class-Int-primitive">Int</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>extend&#95;edges( bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>extract( subset_bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>fill( box:<a href="Geometry-Library-API#class-Box-compound">Box</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>fill( box:<a href="Geometry-Library-API#class-Box-compound">Box</a>, color_gradient:<a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a>, [fn=ColorGradientBitmapFillFn:<a href="Graphics-Library-API#class-ColorGradientBitmapFillFn-singleton">ColorGradientBitmapFillFn</a>], [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>fill( box:<a href="Geometry-Library-API#class-Box-compound">Box</a>, fn:<a href="Graphics-Library-API#class-BitmapFillFn">BitmapFillFn</a>, [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
<tr>
<td>fill( quad:<a href="Geometry-Library-API#class-Quad-compound">Quad</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( triangle:<a href="Geometry-Library-API#class-Triangle-compound">Triangle</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>flip( &h, &v )</td><td></td><td></td></tr>
<tr>
<td>get( x:<a href="Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>get( xy:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>is&#95;opaque()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;power&#95;of&#95;2()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>non&#95;transparent&#95;bounds( &top, &left, &bottom, &right )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Box?</a></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Join two bitmaps side by side - this on the left and rhs on the right. If necessary the shorter bitmap will be aspect-resized to match the height of the taller bitmap before joining. </td></tr>
<tr>
<td>operator/( bottom:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Stack two bitmaps vertically - this bitmap on the top. If necessary the narrower bitmap will be aspect-resized to match the width of the wider bitmap before stacking. </td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>premultiply&#95;alpha()</td><td></td><td>
Multiplies the R,G,B components of each color by their current alpha value - so Color(255,192,0,127) becomes Color(127,95,0,127). </td></tr>
<tr>
<td>reframe( new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>reset( width:<a href="Core-Library-API#class-Int-primitive">Int</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [color=Color(0):<a href="Core-Library-API#class-OptionalDataType-compound">Color?</a>] )</td><td></td><td></td></tr>
<tr>
<td>resize( new_size:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>resize&#95;add&#95;row( src_i:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, multiplier:<a href="Core-Library-API#class-Real-primitive">Real</a>, resize_row_buffer:<a href="Collection-Library-API#class-Real">Real[]</a> )</td><td></td><td></td></tr>
<tr>
<td>resize&#95;to( other:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td></td><td>
Uses a custom algorithm inspired by Bresenham's line drawing algorithm. <br><br>Here's the essential idea of this algorithm. Say we want to resize a set of 10 pixels to be 7 pixels: <br><br>10 pixels 0 0 9 9 0 0 9 9 0 0 <br><br>Mathmatically make 7 copies of each of 10 pixels = 10 groups of 7 0000000 0000000 9999999 9999999 0000000 0000000 9999999 9999999 0000000 0000000 <br><br>Regroup as 7 groups of 10 0000000000 0000999999 9999999900 0000000000 0099999999 9999990000 0000000000 <br><br>Average out into 7 single pixels 0 5 7 0 7 5 0 </td></tr>
<tr>
<td>resize&#95;to&#95;fill( min_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, min_height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [crop=null:<a href="Core-Library-API#class-OptionalDataType-compound">Anchor?</a>] )</td><td></td><td></td></tr>
<tr>
<td>resize&#95;to&#95;fit( max_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, max_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>resize&#95;write&#95;row( dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_i:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, resize_row_buffer:<a href="Collection-Library-API#class-Real">Real[]</a> )</td><td></td><td></td></tr>
<tr>
<td>resized( new_size:<a href="Geometry-Library-API#class-XY-compound">XY</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>resized( new_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, new_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>resized&#95;to&#95;height( new_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Returns a bitmap that has been resized to the specified height. The aspect ratio is preserved. This bitmap is returned if no resizing is required; otherwise a new bitmap is returned. </td></tr>
<tr>
<td>resized&#95;to&#95;width( new_width:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Returns a bitmap that has been resized to the specified width. The aspect ratio is preserved. This bitmap is returned if no resizing is required; otherwise a new bitmap is returned. </td></tr>
<tr>
<td>rotate&#95;180()</td><td></td><td></td></tr>
<tr>
<td>rotate&#95;90( &cw, &ccw )</td><td></td><td></td></tr>
<tr>
<td>save&#95;as&#95;jpeg( file:<a href="FileIO-Library-API#class-File-compound">File</a>, [quality=75:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>save&#95;as&#95;png( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set( x:<a href="Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Core-Library-API#class-Int-primitive">Int</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>set( xy:<a href="Geometry-Library-API#class-XY-compound">XY</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
<tr>
<td>split( tiles_wide:<a href="Core-Library-API#class-Int-primitive">Int</a>, tiles_high:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Collection-Library-API#class-ListDataType">Bitmap[]</a></td><td></td></tr>
<tr>
<td>swap&#95;red&#95;and&#95;blue()</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&#95;png&#95;bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&#95;tiff&#95;bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;TextCanvas&gt;&gt;( &dither, [bg8=CharacterStyle.BG_BLACK:<a href="Core-Library-API#class-Int-primitive">Int</a>], [bg24=Color.BLACK:<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>to&#95;jpeg&#95;bytes( [quality=75:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>trim( &top, &left, &bottom, &right )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>unmultiply&#95;alpha()</td><td></td><td>
Performs the reverse of premultiply_alpha(). Due to integer division, component values may not be exactly the same as before. </td></tr>
<tr>
<td>validate&#95;premultiplied&#95;alpha()</td><td></td><td>
Ensures that pixel data flagged as premultiplied alpha is actually in standard (black-matte) premultiplied form (c*a), correcting or reclassifying the data if not. The whole image is classified as one of three cases and any correction applies the same formula to every pixel: <br><br>1. Every component &lt;= alpha: standard premultiplied alpha. No change. 2. Some component &gt; alpha, but every component &gt;= 255-alpha: the image <br>&nbsp;&nbsp;&nbsp;is premultiplied and matted against white (c&#42;a + (255-a)) - the<br>&nbsp;&nbsp;&nbsp;format some versions of Photoshop place on the clipboard. The white<br>&nbsp;&nbsp;&nbsp;matte is subtracted, leaving standard premultiplied alpha.<br>3. Otherwise the data is not premultiplied at all; the pixel data is <br>&nbsp;&nbsp;&nbsp;left unchanged and is&#95;premultiplied&#95;alpha is set to false.<br><br>A small per-component tolerance absorbs rounding drift introduced by decoding and color matching. </td></tr>
</table>


<a name="class-BitmapBlitFn"><h2>class BitmapBlitFn</h2></a>

extends Function(Bitmap,Int,Int,Bitmap,Int,Int,Int,Int)


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>ALPHA</td><td><a href="Graphics-Library-API#class-AlphaBitmapBlitFn">AlphaBitmapBlitFn</a></td><td></td></tr>
<tr>
<td>OPAQUE</td><td><a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, src_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="enum-BitmapEncodingType"><h2>enum BitmapEncodingType</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>TYPE_TIFF</td><td>0</td><td></td></tr>
<tr>
<td>TYPE_BMP</td><td>1</td><td></td></tr>
<tr>
<td>TYPE_GIF</td><td>2</td><td></td></tr>
<tr>
<td>TYPE_JPEG</td><td>3</td><td></td></tr>
<tr>
<td>TYPE_PNG</td><td>4</td><td></td></tr>
<tr>
<td>TYPE_JPEG2000</td><td>5</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-ListDataType">BitmapEncodingType[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a></td><td></td></tr>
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
<td>operator==( other:<a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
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


<a name="class-BitmapFillFn"><h2>class BitmapFillFn</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
</table>


<a name="class-ColorGradientBitmapFillFn-OBsingletonCB"><h2>class ColorGradientBitmapFillFn [singleton]</h2></a>

extends <a href="Graphics-Library-API#class-BitmapFillFn">BitmapFillFn</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>gradient</td><td><a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
</table>


<a name="class-ColorGradientMultiplyBitmapFillFn-OBsingletonCB"><h2>class ColorGradientMultiplyBitmapFillFn [singleton]</h2></a>

extends <a href="Graphics-Library-API#class-ColorGradientBitmapFillFn-singleton">ColorGradientBitmapFillFn</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>gradient</td><td><a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
</table>


<a name="class-RequireAllTransparentPixels-OBsingletonCB"><h2>class RequireAllTransparentPixels [singleton]</h2></a>

extends <a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>success</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, src_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int-primitive">Int</a>, dest_y1:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_width:<a href="Core-Library-API#class-Int-primitive">Int</a>, blit_height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>check( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


<a name="class-SolidColorBitmapFillFn-OBsingletonCB"><h2>class SolidColorBitmapFillFn [singleton]</h2></a>

extends <a href="Graphics-Library-API#class-BitmapFillFn">BitmapFillFn</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>color</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, [channel_mask=0xFFFFFFFF:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td></td><td></td></tr>
</table>


# BitmapFont.rogue
<a name="class-BitmapFont"><h2>class BitmapFont</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>atlas</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Font strip </td></tr>
<tr>
<td>characters</td><td><a href="Collection-Library-API#class-ListDataType">BitmapFontCharacterInfo[]</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>kerning</td><td><a href="Collection-Library-API#class-Int">Int[]</a></td><td>
Format. kerning[] is indexed into from the "prev_ch" BitmapFontCharacterInfo. <br><br>&nbsp;&nbsp;[count&#95;x,next1,offset1,next2,offset2,..., count&#95;y,next1,offset1,...]<br><br>Conceptual equivalent: <br>&nbsp;&nbsp;local prev&#95;ch = ... : Character<br>&nbsp;&nbsp;local cur&#95;ch = ...  : Character<br>&nbsp;&nbsp;if (kerning and kerning.contains(prev&#95;ch) and kerning[prev&#95;ch].contains(cur&#95;ch))<br>&nbsp;&nbsp;&nbsp;&nbsp;cursor&#95;x += kerning[prev&#95;ch][cur&#95;ch]<br>&nbsp;&nbsp;endIf<br><br>Actual use of kerning data structure: <br>&nbsp;&nbsp;local prev&#95;ch = ... : BitmapFontCharacterInfo<br>&nbsp;&nbsp;local cur&#95;ch = ...  : BitmapFontCharacterInfo<br>&nbsp;&nbsp;local i = prev&#95;ch.kerning&#95;index<br>&nbsp;&nbsp;if (i)<br>&nbsp;&nbsp;&nbsp;&nbsp;local n = kerning[i]<br>&nbsp;&nbsp;&nbsp;&nbsp;++i<br>&nbsp;&nbsp;&nbsp;&nbsp;loop n<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (kerning[i] == prev&#95;ch.character)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cursor&#95;x += kerning[i+1]<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;escapeLoop<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i += 2<br>&nbsp;&nbsp;&nbsp;&nbsp;endLoop<br>&nbsp;&nbsp;endIf<br></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td>
Used by FreeTypeFace.to-&gt;BitmapFont </td></tr>
<tr>
<td>init( atlas:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Caller should next populate font info with calls to add(BitmapFontCharacterInfo) and modifications to .kerning </td></tr>
<tr>
<td>init( font_name:<a href="Core-Library-API#class-String">String</a>, pixel_height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [characters=null:<a href="Core-Library-API#class-String">String</a>], &ascii )</td><td></td><td></td></tr>
<tr>
<td>init( font_name:<a href="Core-Library-API#class-String">String</a>, pixel_height:<a href="Core-Library-API#class-Int-primitive">Int</a>, characters:<a href="Collection-Library-API#class-Character">Character[]</a>, &ascii )</td><td></td><td></td></tr>
<tr>
<td>add( info:<a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a> )</td><td></td><td></td></tr>
<tr>
<td>bitmap( ch:<a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>bitmap( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, position:<a href="Geometry-Library-API#class-XY-compound">XY</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [blit_fn=BitmapBlitFn.ALPHA:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, x:<a href="Core-Library-API#class-Int-primitive">Int</a>, y:<a href="Core-Library-API#class-Int-primitive">Int</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [blit_fn=BitmapBlitFn.ALPHA:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>get( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">BitmapFontCharacterInfo?</a></td><td></td></tr>
<tr>
<td>measure( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Geometry-Library-API#class-XY-compound">XY</a></td><td></td></tr>
</table>


<a name="class-BitmapFontCharacterInfo-OBcompoundCB"><h2>class BitmapFontCharacterInfo [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
kerning <br>&nbsp;&nbsp;Advance mappings for this as the previous character.<br>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( character:<a href="Core-Library-API#class-Character-primitive">Character</a>, offset_x:<a href="Core-Library-API#class-Int-primitive">Int</a>, advance_x:<a href="Core-Library-API#class-Int-primitive">Int</a>, kerning_index:<a href="Core-Library-API#class-Int-primitive">Int</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>advance_x</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bounds</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>character</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>kerning_index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>offset_x</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;BitmapFontCharacterInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Color.rogue
<a name="class-Color-OBcompoundCB"><h2>class Color [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( argb:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>create( argb:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Core-Library-API#class-Int-primitive">Int</a>, g:<a href="Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Core-Library-API#class-Int-primitive">Int</a>, [a=255:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Core-Library-API#class-Real-primitive">Real</a>, g:<a href="Core-Library-API#class-Real-primitive">Real</a>, b:<a href="Core-Library-API#class-Real-primitive">Real</a>, [a=1.0:<a href="Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>argb</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abgr()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>alpha()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>alpha&#95;byte()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>alpha&#95;premultiplied()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>alpha&#95;unmultiplied()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>blue()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>blue&#95;byte()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>green()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>green&#95;byte()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;opaque()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&amp;( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator&#42;( value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>red()</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>red&#95;byte()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>rgba()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Color&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;XYZW&gt;&gt;()</td><td><a href="Geometry-Library-API#class-XYZW-compound">XYZW</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>with&#95;alpha( a:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td>
Sets the alpha channel value 0.0-1.0. </td></tr>
<tr>
<td>with&#95;alpha&#95;byte( a:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td>
Sets the alpha channel byte value 0-255. </td></tr>
<tr>
<td>with&#95;opacity( a:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td>
Multiplies the alpha channel by the given opacity. </td></tr>
</table>


# ColorGradient.rogue
<a name="class-ColorGradient-OBcompoundCB"><h2>class ColorGradient [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( solid_color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a></td><td></td></tr>
<tr>
<td>create( top_color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bottom_color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a></td><td></td></tr>
<tr>
<td>create( top_left:<a href="Graphics-Library-API#class-Color-compound">Color</a>, top_right:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bottom_left:<a href="Graphics-Library-API#class-Color-compound">Color</a>, bottom_right:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>bottom_left</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>bottom_right</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>top_left</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>top_right</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>clip( old_bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a>, new_bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-ColorGradient-compound">ColorGradient</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ColorGradient&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# ColorLerp.rogue
<a name="class-ColorLerp-OBcompoundCB"><h2>class ColorLerp [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:<a href="Graphics-Library-API#class-Color-compound">Color</a>, b:<a href="Graphics-Library-API#class-Color-compound">Color</a>, steps:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Graphics-Library-API#class-ColorLerp-compound">ColorLerp</a></td><td></td></tr>
<tr>
<td>create( a:<a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a>, r:<a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a>, g:<a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a>, b:<a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a> )</td><td><a href="Graphics-Library-API#class-ColorLerp-compound">ColorLerp</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a></td><td></td></tr>
<tr>
<td>b</td><td><a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a></td><td></td></tr>
<tr>
<td>g</td><td><a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a></td><td></td></tr>
<tr>
<td>r</td><td><a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-ColorLerp-compound">ColorLerp</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Color?</a></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;ColorLerp&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


<a name="class-IntLerp-OBcompoundCB"><h2>class IntLerp [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( a:<a href="Core-Library-API#class-Int-primitive">Int</a>, b:<a href="Core-Library-API#class-Int-primitive">Int</a>, steps:<a href="Core-Library-API#class-Int-primitive">Int</a>, [index=0:<a href="Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>a</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>b</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>index</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>steps</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-IntLerp-compound">IntLerp</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>read&#95;another()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;IntLerp&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# FreeType.rogue
<a name="class-FreeTypeCharacter"><h2>class FreeTypeCharacter</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>advance_x</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>bitmap</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>offset_x</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>unicode</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, offset_x:<a href="Core-Library-API#class-Int-primitive">Int</a>, advance_x:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>init( unicode:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>init( unicode:<a href="Core-Library-API#class-Character-primitive">Character</a>, bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, offset_x:<a href="Core-Library-API#class-Int-primitive">Int</a>, advance_x:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>character()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-FreeTypeFace"><h2>class FreeTypeFace</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [search_folders=null:<a href="Collection-Library-API#class-String">String[]</a>] )</td><td><a href="Graphics-Library-API#class-FreeTypeFace">FreeTypeFace</a></td><td></td></tr>
<tr>
<td>create( names:<a href="Collection-Library-API#class-String">String[]</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [search_folders=null:<a href="Collection-Library-API#class-String">String[]</a>] )</td><td><a href="Graphics-Library-API#class-FreeTypeFace">FreeTypeFace</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native123</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>characters</td><td><a href="Collection-Library-API#class-ListDataType">FreeTypeCharacter[]</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>ft_height</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
height we send FT to get height </td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
requested pixel height </td></tr>
<tr>
<td>kerning</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[Character:[Character:Int]]</a></td><td>
if (kerning and kerning.contains(prev_ch) and kerning[prev_ch].contains(cur_ch)) <br>&nbsp;&nbsp;cursor += kerning[prev&#95;ch][cur&#95;ch]<br>endIf </td></tr>
<tr>
<td>max_offset</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
zero or negative </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a>, data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, [error=null:<a href="Core-Library-API#class-String">String</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a>, height:<a href="Core-Library-API#class-Int-primitive">Int</a>, initialize:<a href="Core-Library-API#class-Logical-primitive">Logical</a>, [error=null:<a href="Core-Library-API#class-String">String</a>] )</td><td></td><td>
'initialize' is a dummy argument to disambiguate from create(filepath,height). </td></tr>
<tr>
<td>atlas()</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>render&#95;ascii()</td><td><a href="Collection-Library-API#class-ListDataType">FreeTypeCharacter[]</a></td><td></td></tr>
<tr>
<td>render( characters:<a href="Collection-Library-API#class-Character">Character[]</a> )</td><td><a href="Collection-Library-API#class-ListDataType">FreeTypeCharacter[]</a></td><td></td></tr>
<tr>
<td>render( new_characters:<a href="Collection-Library-API#class-ListDataType">FreeTypeCharacter[]</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;BitmapFont&gt;&gt;()</td><td><a href="Graphics-Library-API#class-BitmapFont">BitmapFont</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;BitmapFont&gt;&gt;( font:<a href="Graphics-Library-API#class-BitmapFont">BitmapFont</a> )</td><td><a href="Graphics-Library-API#class-BitmapFont">BitmapFont</a></td><td></td></tr>
</table>


# HSV.rogue
<a name="class-HSV-OBcompoundCB"><h2>class HSV [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-HSV-compound">HSV</a></td><td>
Creates a HSV compound from the given Color compound. </td></tr>
<tr>
<td>create( hue:<a href="Core-Library-API#class-Real-primitive">Real</a>, saturation:<a href="Core-Library-API#class-Real-primitive">Real</a>, value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-HSV-compound">HSV</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>hue</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>saturation</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-HSV-compound">HSV</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Color&gt;&gt;()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;HSV&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# RealColor.rogue
<a name="class-RealColor-OBcompoundCB"><h2>class RealColor [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>create( red:<a href="Core-Library-API#class-Real-primitive">Real</a>, green:<a href="Core-Library-API#class-Real-primitive">Real</a>, blue:<a href="Core-Library-API#class-Real-primitive">Real</a>, [alpha=1.0:<a href="Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>alpha</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>blue</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>green</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>red</td><td><a href="Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator&#42;( other:<a href="Graphics-Library-API#class-RealColor-compound">RealColor</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator&#42;( value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Graphics-Library-API#class-RealColor-compound">RealColor</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator+( value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Graphics-Library-API#class-RealColor-compound">RealColor</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator-( value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="Graphics-Library-API#class-RealColor-compound">RealColor</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator/( value:<a href="Core-Library-API#class-Real-primitive">Real</a> )</td><td><a href="Graphics-Library-API#class-RealColor-compound">RealColor</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-RealColor-compound">RealColor</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Color&gt;&gt;()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;RealColor&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


