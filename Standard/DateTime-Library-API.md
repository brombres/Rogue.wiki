# Date.rogue
<a name="class-Date-OBcompoundCB"><h2>class Date [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
Uses algorithms from: <br>&nbsp;&nbsp;http://www.herongyang.com/year/Program-Gregorian-Calendar-Algorithm.html<br><br>January 1, 2000 is stored as year=2000, month=1, day=1 
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>day_names</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>month_names</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>standard_days_in_month</td><td><a href="Standard/Collection-Library-API#class-Int">Int[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( date:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>create( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, day:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>day&#95;of&#95;year( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, day:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>days&#95;in&#95;month( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>days&#95;in&#95;year( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;leap&#95;year( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>mdy( month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, day:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>month&#95;name&#95;to&#95;index( month_name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
January-&gt;1, December-&gt;12 <br>&nbsp;Accepts partial month names e.g. "Jan"<br></td></tr>
<tr>
<td>today()</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>ymd( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, day:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>day</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>month</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>year</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>day&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>day&#95;of&#95;week()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Returns a value 0..6 </td></tr>
<tr>
<td>day&#95;of&#95;year()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Returns a day 0..364/365 </td></tr>
<tr>
<td>days&#95;in&#95;month()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>days&#95;in&#95;year()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>decremented()</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>incremented()</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>month&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( days:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>operator+( interval:<a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>operator-( days:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>operator-( interval:<a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/DateTime-Library-API#class-Date-compound">Date</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
Returns the number of days between the two dates </td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/DateTime-Library-API#class-Date-compound">Date</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
For Dates the hash code contains all necessary info so we can use it to compare safely </td></tr>
<tr>
<td>operator==( other:<a href="Standard/DateTime-Library-API#class-Date-compound">Date</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Date&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( [format="yyyy-mm-dd":<a href="Standard/Core-Library-API#class-String">String</a>], &verbose )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
Format: <br>&nbsp;&nbsp;yyyy  - 4-digit year<br>&nbsp;&nbsp;yy    - 2-digit year<br>&nbsp;&nbsp;mm    - Month with leading 0 if necessary<br>&nbsp;&nbsp;m     - Month without any leading 0<br>&nbsp;&nbsp;month - Month name spelled out<br>&nbsp;&nbsp;mon   - 3-letter month name<br>&nbsp;&nbsp;dd    - Day with leading 0 if necessary<br>&nbsp;&nbsp;d     - Day without any leading 0<br></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>verbose()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-DateInterval-OBcompoundCB"><h2>class DateInterval [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( years:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, months:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, days:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a></td><td></td></tr>
<tr>
<td>days( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a></td><td></td></tr>
<tr>
<td>months( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a></td><td></td></tr>
<tr>
<td>years( n:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>days</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>months</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>years</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( date:<a href="Standard/DateTime-Library-API#class-Date-compound">Date</a> )</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a> )</td><td><a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a> )</td><td><a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/DateTime-Library-API#class-DateInterval-compound">DateInterval</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;DateInterval&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Time.rogue
<a name="class-Time-OBcompoundCB"><h2>class Time [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( hour:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, minute:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [second=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [millisecond=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>create( text:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>create( total_ms:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>from&#95;timestamp( timestamp:<a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>now()</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>total_ms</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>days()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hour()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;am()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pm()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>millisecond()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>minute()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/DateTime-Library-API#class-Time-compound">Time</a> )</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/DateTime-Library-API#class-Time-compound">Time</a> )</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/DateTime-Library-API#class-Time-compound">Time</a> )</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/DateTime-Library-API#class-Time-compound">Time</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>second()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Time&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( format:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td>
format <br>&nbsp;&nbsp;hh24  - hour in 24-hour format with possible leading 0<br>&nbsp;&nbsp;hh12  - hour in 12-hour format with possible leading 0<br>&nbsp;&nbsp;hh    - same as hh24<br>&nbsp;&nbsp;h24   - hour in 24-hour format without any leading 0<br>&nbsp;&nbsp;h12   - hour in 12-hour format without any leading 0<br>&nbsp;&nbsp;h     - same as h24<br>&nbsp;&nbsp;mm    - minutes with possible leading 0<br>&nbsp;&nbsp;m     - minutes without any leading 0<br>&nbsp;&nbsp;ss    - seconds with possible leading 0<br>&nbsp;&nbsp;s     - seconds without any leading 0<br>&nbsp;&nbsp;ms    - 3-digit milliseconds with possible leading 0's<br>&nbsp;&nbsp;ampm  - replaced with 'am' or 'pm' as appropriate<br>&nbsp;&nbsp;AMPM  - replaced with 'AM' or 'PM' as appropriate<br>&nbsp;&nbsp;am/pm - replaced with 'am' or 'pm' as appropriate<br>&nbsp;&nbsp;AM/PM - replaced with 'AM' or 'PM' as appropriate<br>&nbsp;&nbsp;am    - same as ampm<br>&nbsp;&nbsp;pm    - same as ampm<br>&nbsp;&nbsp;AM    - same as AMPM<br>&nbsp;&nbsp;PM    - same as AMPM<br></td></tr>
<tr>
<td>total&#95;days()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>total&#95;hours()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>total&#95;minutes()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# TimeInterval.rogue
<a name="class-TimeInterval-OBcompoundCB"><h2>class TimeInterval [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Description
This time interval can be broken down into days, hours, minutes, seconds, and milliseconds. Those values are all independent and precise. 
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [flag=true:<a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a>], [days=0:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>], [hours=0:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>], [minutes=0:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>], [seconds=0:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>], [milliseconds=0:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a>] )</td><td><a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a></td><td>
'flag' is ignored and is a kludge to disambiguate the compound initializers from this global create method. </td></tr>
<tr>
<td>create( total_ms:<a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a> )</td><td><a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a></td><td></td></tr>
<tr>
<td>hms( hours:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, minutes:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, seconds:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>, [ms=0:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>total_ms</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>days()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hours()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>is&#95;negative()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>milliseconds()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>minutes()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a> )</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>seconds()</td><td><a href="Standard/Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TimeInterval&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>total&#95;days()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>total&#95;hours()</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# Timestamp.rogue
<a name="class-Timestamp-OBcompoundCB"><h2>class Timestamp [compound]</h2></a>

incorporates <a href="Standard/Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>month_names</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>weekday_names</td><td><a href="Standard/Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( [value=System.time:<a href="Standard/Core-Library-API#class-Real-primitive">Real</a>] )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>create( date:<a href="Standard/DateTime-Library-API#class-Date-compound">Date</a>, time:<a href="Standard/DateTime-Library-API#class-Time-compound">Time</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>create( date:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>create( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, day:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, [hour=12:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [minute=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [second=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>], [millisecond=0:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>] )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td>
A year earlier than 1970 will result a date of 1969-12-31 on Mac at least. Therefore take the opportunity to adjust years &lt; 100 to be prefixed with the current century, e.g. 19 -&gt; 2019. </td></tr>
<tr>
<td>gmt&#95;time&#95;zone&#95;offset()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
From: https://stackoverflow.com/a/44063597/135791 </td></tr>
<tr>
<td>month&#95;name&#95;to&#95;index( month_name:<a href="Standard/Core-Library-API#class-String">String</a> )</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td>
January-&gt;1, December-&gt;12 Accepts partial month names e.g. "Jan" </td></tr>
<tr>
<td>now()</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>ymd( year:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, month:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a>, day:<a href="Standard/Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td>
Use hour 12 instead of hour 0 as a default so that time change won't mess up the result of adding 24 hours to date </td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>value</td><td><a href="Standard/Core-Library-API#class-Real-primitive">Real</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>day()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>hour()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>hour12()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;am()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;pm()</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>millisecond()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>minute()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>month()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>month&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator+( other:<a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>operator-( other:<a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="Standard/DateTime-Library-API#class-TimeInterval-compound">TimeInterval</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="Standard/Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="Standard/Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>or&#95;newer( other:<a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>or&#95;older( other:<a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="Standard/DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="Standard/IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>second()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Date&gt;&gt;()</td><td><a href="Standard/DateTime-Library-API#class-Date-compound">Date</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;Timestamp&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Time&gt;&gt;()</td><td><a href="Standard/DateTime-Library-API#class-Time-compound">Time</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Standard/Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;( &ymd, &hms, &ms, &format=24, &mdy )</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Standard/Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>weekday()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>weekday&#95;name()</td><td><a href="Standard/Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>year()</td><td><a href="Standard/Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


