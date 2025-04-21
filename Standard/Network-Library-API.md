# Sockets.rogue
<a name="class-BasicServerSocket"><h2>class BasicServerSocket</h2></a>

extends <a href="Standard/Network-Library-API#class-ServerSocket">ServerSocket</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native104</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>@native105</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>is_listening</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>port</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket_id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( port:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>accept&#95;connection()</td><td><a href="Standard/Network-Library-API#class-BasicSocket">BasicSocket</a></td><td>
Returns null if no connections are being attempted. </td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>is&#95;listening()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>port()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket&#95;id()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-BasicSocket"><h2>class BasicSocket</h2></a>

extends <a href="Standard/Network-Library-API#class-Socket">Socket</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native102</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>port</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>printer</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader</td><td><a href="Standard/Network-Library-API#class-BasicSocketReader">BasicSocketReader</a></td><td></td></tr>
<tr>
<td>remote_address</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remote_ip</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>socket_id</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>state</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>writer</td><td><a href="Standard/Network-Library-API#class-BasicSocketWriter">BasicSocketWriter</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( remote_address:<a href="Standard/Core-Library-API#class-String">String</a>, port:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td>
$if (USING_THREADS) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Thread( this=&gt;handle&#95;connection )<br>$else </td></tr>
<tr>
<td>init( socket_id:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td>
Internal use - used by BasicServerSocket </td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>handle&#95;connection()</td><td></td><td></td></tr>
<tr>
<td>is&#95;closed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;connected()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;connecting()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>output()</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remote&#95;ip()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>socket&#95;id()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>writer()</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


<a name="class-BasicSocketReader"><h2>class BasicSocketReader</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native103</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>buffer_count</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>buffer_pos</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>socket</td><td><a href="Standard/Network-Library-API#class-BasicSocket">BasicSocket</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( socket:<a href="Standard/Network-Library-API#class-BasicSocket">BasicSocket</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Network-Library-API#class-BasicSocketReader">BasicSocketReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-BasicSocketWriter"><h2>class BasicSocketWriter</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>

incorporates <a href="Standard/IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>position</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>socket</td><td><a href="Standard/Network-Library-API#class-BasicSocket">BasicSocket</a></td><td></td></tr>
<tr>
<td>write_buffer</td><td><a href="Standard/Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( socket:<a href="Standard/Network-Library-API#class-BasicSocket">BasicSocket</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="Standard/Network-Library-API#class-BasicSocketWriter">BasicSocketWriter</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Standard/Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Standard/Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( list:<a href="Standard/Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( value:<a href="Standard/Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
</table>


<a name="class-ServerSocket"><h2>class ServerSocket</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
Abstract base class of BasicServerSocket and SecureServerSocket 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( port:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Network-Library-API#class-ServerSocket">ServerSocket</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>accept&#95;connection()</td><td><a href="Standard/Network-Library-API#class-Socket">Socket</a></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>is&#95;listening()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>port()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>socket&#95;id()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


<a name="class-Socket"><h2>class Socket</h2></a>

extends <a href="Standard/Core-Library-API#class-Object">Object</a>


### Description
Abstract base class of BasicSocket and SecureSocket 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( remote_address:<a href="Standard/Core-Library-API#class-String">String</a>, port:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Network-Library-API#class-Socket">Socket</a></td><td></td></tr>
<tr>
<td>create( socket_id:<a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Standard/Network-Library-API#class-Socket">Socket</a></td><td>
Internal use only - used by BasicServerSocket. </td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>is&#95;closed()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;connected()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;connecting()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>output()</td><td><a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="Standard/IO-Library-API#class-ReaderDataType-aspect">Reader&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
<tr>
<td>remote&#95;ip()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>socket&#95;id()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>writer()</td><td><a href="Standard/IO-Library-API#class-WriterDataType-aspect">Writer&lt;&lt;Byte&gt;&gt;</a></td><td></td></tr>
</table>


