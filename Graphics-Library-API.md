<a name="Graphics"><h1>Graphics</h1></a>

## Bitmap.rogue
<a name="class-AlphaBitmapBlitFn"><h3>class AlphaBitmapBlitFn</h3></a>

extends <a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, src_y1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest_y1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, blit_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, blit_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-AlphaFillBitmapBlitFn"><h3>class AlphaFillBitmapBlitFn</h3></a>

extends <a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>color</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, src_y1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest_y1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, blit_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, blit_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-Bitmap"><h3>class Bitmap</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>transparent_checkerboard_evens</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>transparent_checkerboard_odds</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>create( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode_bmp( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode_heic( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode_jpeg( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode_png( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode_webp( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>detect_string( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a>, index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, string:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>encode_data( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a>, [width=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Creates a bitmap that uses the raw bytes as pixel values so that a chunk ofdata can be saved as a PNG or other lossless format. Use decode_data[] toreverse the process.<br><br>Every three bytes is stored as an R,G,B value with an alpha of 255 (1.0).We can't reliably use the alpha byte as storage because various graphicsroutines will fuss with alpha values in one way or another. Examples includepremultiplying RGBxA upon loading and using 7-bit alpha instead of 8-bit alpha.</td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_premultiplied_alpha</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>pixels</td><td><a href="#class-ListDataType">Color[]</a></td><td></td></tr>
<tr>
<td>width</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( existing:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, [color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>init( size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, pixels:<a href="#class-ListDataType">Color[]</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>init( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, pixels:<a href="#class-ListDataType">Color[]</a> )</td><td></td><td></td></tr>
<tr>
<td>cloned()</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>convert_gray_to_alpha()</td><td></td><td></td></tr>
<tr>
<td>expand_to_power_of_2()</td><td></td><td></td></tr>
<tr>
<td>is_opaque()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>make_power_of_2()</td><td></td><td></td></tr>
<tr>
<td>premultiply_alpha()</td><td></td><td>
Multiplies the R,G,B components of each color by their currentalpha value - so Color(255,192,0,127) becomes Color(127,95,0,127).</td></tr>
<tr>
<td>rotate_180()</td><td></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
<tr>
<td>swap_red_and_blue()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to_png_bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to_tiff_bytes()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>unmultiply_alpha()</td><td></td><td>
Performs the reverse of premultiply_alpha(). Due to integer division,component values may not be exactly the same as before.</td></tr>
<tr>
<td>add_rows( rows:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [color=0:<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, [dest_position=IntXY(0,0):<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>], [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, [pos=IntXY(0,0):<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>], [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>blit( dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [blit_fn=BitmapBlitFn.OPAQUE:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>clear( [color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>crop( delta:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>crop( left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>crop( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>cropped( delta:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>cropped( left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>cropped( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>decode_data( [start_x=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [start_y=0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [byte_count=-1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [bytes=Byte[]:<a href="Collection-Library-API#class-Byte">Byte[]</a>] )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td>
See encode_data()</td></tr>
<tr>
<td>draw( box:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( box:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, channel_mask:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>draw( line:<a href="Geometry-Library-API#class-Line-compound">Line</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, [thickness=1:<a href="Core-Library-API#class-Real64-primitive">Real64</a>] )</td><td></td><td></td></tr>
<tr>
<td>expand( delta:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>expand( left:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, top:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, right:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bottom:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>extend_edges( bounds:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( box:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( box:<a href="Geometry-Library-API#class-IntBox-compound">IntBox</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a>, channel_mask:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( quad:<a href="Geometry-Library-API#class-Quad-compound">Quad</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>fill( triangle:<a href="Geometry-Library-API#class-Triangle-compound">Triangle</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>flip( &h, &v )</td><td></td><td></td></tr>
<tr>
<td>get( x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>get( xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator+( rhs:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Join two bitmaps side by side - this on the left and rhs on the right.If necessary the shorter bitmap will be aspect-resized to match the height of thetaller bitmap before joining.</td></tr>
<tr>
<td>operator/( bottom:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Stack two bitmaps vertically - this bitmap on the top.If necessary the narrower bitmap will be aspect-resized to match the width of thewider bitmap before stacking.</td></tr>
<tr>
<td>reframe( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [pad_color=Color(0):<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td></td><td></td></tr>
<tr>
<td>reset( width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [color=Color(0):<a href="#class-OptionalDataType-compound">Color?</a>] )</td><td></td><td></td></tr>
<tr>
<td>resize( new_size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td></td><td></td></tr>
<tr>
<td>resize( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>resize_add_row( src_i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, multiplier:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, resize_row_buffer:<a href="#class-ListDataType">Real64[]</a> )</td><td></td><td></td></tr>
<tr>
<td>resize_to( other:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a> )</td><td></td><td>
Uses a custom algorithm inspired by Bresenham's line drawing algorithm.<br><br>Here's the essential idea of this algorithm. Say we want to resize a setof 10 pixels to be 7 pixels:<br><br>10 pixels0 0 9 9 0 0 9 9 0 0<br><br>Mathmatically make 7 copies of each of 10 pixels = 10 groups of 70000000 0000000 9999999 9999999 0000000 0000000 9999999 9999999 0000000 0000000<br><br>Regroup as 7 groups of 100000000000 0000999999 9999999900 0000000000 0099999999 9999990000 0000000000<br><br>Average out into 7 single pixels0 5 7 0 7 5 0</td></tr>
<tr>
<td>resize_to_fill( min_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, min_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, crop:<a href="#class-OptionalDataType-compound">Anchor?</a> )</td><td></td><td></td></tr>
<tr>
<td>resize_to_fit( max_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, max_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>resize_write_row( dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_i:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, resize_row_buffer:<a href="#class-ListDataType">Real64[]</a> )</td><td></td><td></td></tr>
<tr>
<td>resized( new_size:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>resized( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>resized_to_height( new_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Returns a bitmap that has been resized to the specified height.The aspect ratio is preserved. This bitmap is returned if noresizing is required; otherwise a new bitmap is returned.</td></tr>
<tr>
<td>resized_to_width( new_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Returns a bitmap that has been resized to the specified width.The aspect ratio is preserved. This bitmap is returned if noresizing is required; otherwise a new bitmap is returned.</td></tr>
<tr>
<td>rotate_90( &cw, &ccw )</td><td></td><td></td></tr>
<tr>
<td>save_as_jpeg( file:<a href="FileIO-Library-API#class-File-compound">File</a>, [quality=75:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>save_as_png( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set( x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>set( xy:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td></td><td></td></tr>
<tr>
<td>split( tiles_wide:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, tiles_high:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="#class-ListDataType">Bitmap[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::TextCanvas>>( &dither, [bg8=CharacterStyle.BG_BLACK:<a href="Core-Library-API#class-Int32-primitive">Int32</a>], [bg24=Color.BLACK:<a href="Graphics-Library-API#class-Color-compound">Color</a>] )</td><td><a href="Console-Library-API#class-TextCanvas">TextCanvas</a></td><td></td></tr>
<tr>
<td>to_jpeg_bytes( [quality=75:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


<a name="class-BitmapBlitFn"><h3>class BitmapBlitFn</h3></a>

extends Function(Bitmap,Int32,Int32,Bitmap,Int32,Int32,Int32,Int32)


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>ALPHA</td><td><a href="Graphics-Library-API#class-AlphaBitmapBlitFn">AlphaBitmapBlitFn</a></td><td></td></tr>
<tr>
<td>OPAQUE</td><td><a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>call( src:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, src_x1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, src_y1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, dest_x1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, dest_y1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, blit_width:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, blit_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="enum-BitmapEncodingType"><h3>enum BitmapEncodingType</h3></a>


#### Categories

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


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">BitmapEncodingType[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a></td><td></td></tr>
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
<td>operator==( other:<a href="Graphics-Library-API#enum-BitmapEncodingType">BitmapEncodingType</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## BitmapFont.rogue
<a name="class-BitmapFont"><h3>class BitmapFont</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>atlas</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td>
Font strip</td></tr>
<tr>
<td>characters</td><td><a href="#class-ListDataType">BitmapFontCharacterInfo[]</a></td><td></td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>kerning</td><td><a href="#class-ListDataType">Int32[]</a></td><td>
Format. kerning[] is indexed into from the "prev_ch" BitmapFontCharacterInfo.<br><br>&nbsp;&nbsp;[count&#95;x,next1,offset1,next2,offset2,..., count&#95;y,next1,offset1,...]<br><br>Conceptual equivalent:<br>&nbsp;&nbsp;local prev&#95;ch = ... : Character<br>&nbsp;&nbsp;local cur&#95;ch = ...  : Character<br>&nbsp;&nbsp;if (kerning and kerning.contains(prev&#95;ch) and kerning[prev&#95;ch].contains(cur&#95;ch))<br>&nbsp;&nbsp;&nbsp;&nbsp;cursor&#95;x += kerning[prev&#95;ch][cur&#95;ch]<br>&nbsp;&nbsp;endIf<br><br>Actual use of kerning data structure:<br>&nbsp;&nbsp;local prev&#95;ch = ... : BitmapFontCharacterInfo<br>&nbsp;&nbsp;local cur&#95;ch = ...  : BitmapFontCharacterInfo<br>&nbsp;&nbsp;local i = prev&#95;ch.kerning&#95;index<br>&nbsp;&nbsp;if (i)<br>&nbsp;&nbsp;&nbsp;&nbsp;local n = kerning[i]<br>&nbsp;&nbsp;&nbsp;&nbsp;++i<br>&nbsp;&nbsp;&nbsp;&nbsp;loop n<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (kerning[i] == prev&#95;ch.character)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cursor&#95;x += kerning[i+1]<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;escapeLoop<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i += 2<br>&nbsp;&nbsp;&nbsp;&nbsp;endLoop<br>&nbsp;&nbsp;endIf<br></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td>
Used by FreeTypeFace.to-&gt;BitmapFont</td></tr>
<tr>
<td>init( atlas:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Caller should next populate font info with calls to add(BitmapFontCharacterInfo) and modificationsto .kerning</td></tr>
<tr>
<td>init( font_name:<a href="Core-Library-API#class-String">String</a>, pixel_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, characters:<a href="#class-ListDataType">Character[]</a>, &ascii )</td><td></td><td></td></tr>
<tr>
<td>init( font_name:<a href="Core-Library-API#class-String">String</a>, pixel_height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, characters:<a href="Core-Library-API#class-String">String</a>, &ascii )</td><td></td><td></td></tr>
<tr>
<td>add( info:<a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a> )</td><td></td><td></td></tr>
<tr>
<td>bitmap( ch:<a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>bitmap( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, position:<a href="Geometry-Library-API#class-IntXY-compound">IntXY</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [blit_fn=BitmapBlitFn.ALPHA:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>draw( text:<a href="Core-Library-API#class-String">String</a>, dest_bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, y:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [anchor=Anchor.TOP_LEFT:<a href="Geometry-Library-API#class-Anchor-compound">Anchor</a>], [blit_fn=BitmapBlitFn.ALPHA:<a href="Graphics-Library-API#class-BitmapBlitFn">BitmapBlitFn</a>] )</td><td></td><td></td></tr>
<tr>
<td>get( ch:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td><a href="#class-OptionalDataType-compound">BitmapFontCharacterInfo?</a></td><td></td></tr>
<tr>
<td>measure( text:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Geometry-Library-API#class-IntXY-compound">IntXY</a></td><td></td></tr>
</table>


<a name="class-BitmapFontCharacterInfo-OBcompoundCB"><h3>class BitmapFontCharacterInfo [compound]</h3></a>


kerning<br>&nbsp;&nbsp;Advance mappings for this as the previous character.<br>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( character:<a href="Core-Library-API#class-Character-primitive">Character</a>, offset_x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, advance_x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, kerning_index:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, bounds:<a href="Geometry-Library-API#class-Box-compound">Box</a> )</td><td><a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>advance_x</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bounds</td><td><a href="Geometry-Library-API#class-Box-compound">Box</a></td><td></td></tr>
<tr>
<td>character</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>kerning_index</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>offset_x</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;BitmapFontCharacterInfo&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-BitmapFontCharacterInfo-compound">BitmapFontCharacterInfo</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


## Color.rogue
<a name="class-Color-OBcompoundCB"><h3>class Color [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( argb:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, g:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, b:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [a=255:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>create( r:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, g:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, b:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, [a=1.0:<a href="Core-Library-API#class-Real64-primitive">Real64</a>] )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>argb</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>alpha()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>alpha_byte()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>alpha_premultiplied()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>alpha_unmultiplied()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>blue()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>blue_byte()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>green()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>green_byte()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is_opaque()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>red()</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>red_byte()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;Color&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator&( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator*( other:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>with_alpha( a:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>with_alpha_byte( a:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>with_opacity( a:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
</table>


## FreeType.rogue
<a name="class-FreeTypeCharacter"><h3>class FreeTypeCharacter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Drawing algorithm:<br><br>local cursor_x, cursor_y : Int32local prev_ch : CharacterforEach (ch in text)<br>&nbsp;&nbsp;local info = character&#95;info[ch]<br>&nbsp;&nbsp;if (info)<br>&nbsp;&nbsp;&nbsp;&nbsp;cursor&#95;x += info.offset&#95;x<br>&nbsp;&nbsp;&nbsp;&nbsp;if (prev&#95;ch)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (kerning)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;local k1 = kerning.find(prev&#95;ch)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (k1)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;local k2 = kerning.find(ch)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (k2) cursor&#95;x += k2.value<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;&nbsp;&nbsp;endIf<br>&nbsp;&nbsp;&nbsp;&nbsp;info.bitmap.blit( destination&#95;bitmap, cursor&#95;x+info.offset&#95;x, cursor&#95;y )<br>&nbsp;&nbsp;&nbsp;&nbsp;cursor&#95;x += info.advance&#95;x<br>&nbsp;&nbsp;&nbsp;&nbsp;prev&#95;ch = ch<br>&nbsp;&nbsp;endIf<br>endForEach
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>advance_x</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>bitmap</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>character</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>offset_x</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, offset_x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, advance_x:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( character:<a href="Core-Library-API#class-Character-primitive">Character</a> )</td><td></td><td></td></tr>
<tr>
<td>init( character:<a href="Core-Library-API#class-Character-primitive">Character</a>, bitmap:<a href="Graphics-Library-API#class-Bitmap">Bitmap</a>, offset_x:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, advance_x:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-FreeTypeFace"><h3>class FreeTypeFace</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Example<br><br>uses Graphics<br><br>local face_name = which{ System.is_linux:"Garuda" || "Arial" }local face = FreeTypeFace( face_name, 64 )assert facelocal characters = Character[]characters.add( forEach in 32..126 )local info = face.render( characters )local total_w = 0total_w += (forEach in info).bitmap.widthlocal atlas = Bitmap(total_w,face.height)local x = 0forEach (ch in info)<br>&nbsp;&nbsp;ch.bitmap.blit( atlas, x, 0 )<br>&nbsp;&nbsp;x += ch.bitmap.width<br>endForEachatlas.save_as_png( File("Font.png") )
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, search_folders:<a href="Collection-Library-API#class-String">String[]</a> )</td><td><a href="Graphics-Library-API#class-FreeTypeFace">FreeTypeFace</a></td><td></td></tr>
<tr>
<td>create( names:<a href="Collection-Library-API#class-String">String[]</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, search_folders:<a href="Collection-Library-API#class-String">String[]</a> )</td><td><a href="Graphics-Library-API#class-FreeTypeFace">FreeTypeFace</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>characters</td><td><a href="#class-ListDataType">FreeTypeCharacter[]</a></td><td></td></tr>
<tr>
<td>data</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>ft_height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
height we send FT to get height</td></tr>
<tr>
<td>height</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
requested pixel height</td></tr>
<tr>
<td>kerning</td><td><a href="#class-TableKeyTypeValueType">[Character:[Character:Int32]]</a></td><td>
if (kerning and kerning.contains(prev_ch) and kerning[prev_ch].contains(cur_ch))<br>&nbsp;&nbsp;cursor += kerning[prev&#95;ch][cur&#95;ch]<br>endIf</td></tr>
<tr>
<td>max_offset</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
zero or negative</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a>, data:<a href="Collection-Library-API#class-Byte">Byte[]</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a>, height:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, initialize:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td>
'initialize' is a dummy argument to disambiguate from create(filepath,height).</td></tr>
<tr>
<td>atlas()</td><td><a href="Graphics-Library-API#class-Bitmap">Bitmap</a></td><td></td></tr>
<tr>
<td>render_ascii()</td><td><a href="#class-ListDataType">FreeTypeCharacter[]</a></td><td></td></tr>
<tr>
<td>to<<Graphics::BitmapFont>>()</td><td><a href="Graphics-Library-API#class-BitmapFont">BitmapFont</a></td><td></td></tr>
<tr>
<td>render( characters:<a href="#class-ListDataType">Character[]</a> )</td><td><a href="#class-ListDataType">FreeTypeCharacter[]</a></td><td></td></tr>
<tr>
<td>render( new_characters:<a href="#class-ListDataType">FreeTypeCharacter[]</a> )</td><td></td><td></td></tr>
<tr>
<td>to<<Graphics::BitmapFont>>( font:<a href="Graphics-Library-API#class-BitmapFont">BitmapFont</a> )</td><td><a href="Graphics-Library-API#class-BitmapFont">BitmapFont</a></td><td></td></tr>
<tr>
<td>_ensure_strict_height_limit( characters:<a href="#class-ListDataType">FreeTypeCharacter[]</a> )</td><td></td><td></td></tr>
</table>


## HSV.rogue
<a name="class-HSV-OBcompoundCB"><h3>class HSV [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( color:<a href="Graphics-Library-API#class-Color-compound">Color</a> )</td><td><a href="Graphics-Library-API#class-HSV-compound">HSV</a></td><td>
Creates a HSV compound from the given Color compound.</td></tr>
<tr>
<td>create( hue:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, saturation:<a href="Core-Library-API#class-Real64-primitive">Real64</a>, value:<a href="Core-Library-API#class-Real64-primitive">Real64</a> )</td><td><a href="Graphics-Library-API#class-HSV-compound">HSV</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>hue</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>saturation</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
<tr>
<td>value</td><td><a href="Core-Library-API#class-Real64-primitive">Real64</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hash_code()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Graphics::Color>>()</td><td><a href="Graphics-Library-API#class-Color-compound">Color</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;HSV&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Graphics-Library-API#class-HSV-compound">HSV</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


