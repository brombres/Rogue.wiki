<a name="Network"><h1>Network</h1></a>

## Sockets.rogue
<a name="class-BasicServerSocket"><h3>class BasicServerSocket</h3></a>

extends <a href="Network-Library-API#class-ServerSocket">ServerSocket</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>is_listening</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>port</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket_id</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( port:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>accept_connection()</td><td><a href="Network-Library-API#class-BasicSocket">BasicSocket</a></td><td>
Returns null if no connections are being attempted.</td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>is_listening()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>port()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket_id()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-BasicSocket"><h3>class BasicSocket</h3></a>

extends <a href="Network-Library-API#class-Socket">Socket</a>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>port</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>printer</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader</td><td><a href="Network-Library-API#class-BasicSocketReader">BasicSocketReader</a></td><td></td></tr>
<tr>
<td>remote_address</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remote_ip</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>socket_id</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>state</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>writer</td><td><a href="Network-Library-API#class-BasicSocketWriter">BasicSocketWriter</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( remote_address:<a href="Core-Library-API#class-String">String</a>, port:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
$if (USING_THREADS)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Thread( this=&gt;handle_connection )<br>$else</td></tr>
<tr>
<td>init( socket_id:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
Internal use - used by BasicServerSocket</td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>handle_connection()</td><td></td><td></td></tr>
<tr>
<td>is_closed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_connected()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_connecting()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>output()</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remote_ip()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>socket_id()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>writer()</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


<a name="class-BasicSocketReader"><h3>class BasicSocketReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer_count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>buffer_pos</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket</td><td><a href="Network-Library-API#class-BasicSocket">BasicSocket</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( socket:<a href="Network-Library-API#class-BasicSocket">BasicSocket</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Network-Library-API#class-BasicSocketReader">BasicSocketReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Byte[]>>()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


<a name="class-BasicSocketWriter"><h3>class BasicSocketWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket</td><td><a href="Network-Library-API#class-BasicSocket">BasicSocket</a></td><td></td></tr>
<tr>
<td>write_buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( socket:<a href="Network-Library-API#class-BasicSocket">BasicSocket</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="Network-Library-API#class-BasicSocketWriter">BasicSocketWriter</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek_end()</td><td></td><td></td></tr>
<tr>
<td>on_end_use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ServerSocket"><h3>class ServerSocket</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Abstract base class of BasicServerSocket and SecureServerSocket
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( port:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Network-Library-API#class-ServerSocket">ServerSocket</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>accept_connection()</td><td><a href="Network-Library-API#class-Socket">Socket</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>is_listening()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>port()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket_id()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-Socket"><h3>class Socket</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Abstract base class of BasicSocket and SecureSocket
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( remote_address:<a href="Core-Library-API#class-String">String</a>, port:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Network-Library-API#class-Socket">Socket</a></td><td></td></tr>
<tr>
<td>create( socket_id:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Network-Library-API#class-Socket">Socket</a></td><td>
Internal use only - used by BasicServerSocket.</td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>is_closed()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_connected()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_connecting()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output()</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remote_ip()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>socket_id()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>writer()</td><td><a href="#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


