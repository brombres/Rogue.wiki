# File.rogue
<a name="class-File-OBcompoundCB"><h2>class File [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="FileIO-Library-API#class-File-compound">File</a>, right:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="FileIO-Library-API#class-File-compound">File</a>, right:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator+( left:<a href="Core-Library-API#class-String">String</a>, right:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>appending( suffix:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
"filename.png".appending("@2x") -&gt; "filename@2x.png" "filename.png".appending(null) -&gt; "filename.png" </td></tr>
<tr>
<td>character&#95;writer()</td><td><a href="IO-Library-API#class-CharacterToUTF8ByteWriter">CharacterToUTF8ByteWriter</a></td><td></td></tr>
<tr>
<td>common&#95;folder( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>contains&#95;wildcards()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this folder contains a file with the given pattern. </td></tr>
<tr>
<td>conventional&#95;filepath()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>copy&#95;to( destination:<a href="FileIO-Library-API#class-File-compound">File</a>, &if_different, &if_newer, &dry_run, &verbose, &ignore_hidden )</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int?</a></td><td>
Copies a file or the contents of a folder to a specified file or folder. Returns the count of files copied or null on an error. </td></tr>
<tr>
<td>crc32()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>create&#95;folder()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Creates the specified folder along with intermediate folders if necessary.  Returns 'true' on success or if the filepath already exists as a folder.  Returns 'false' on failure to </td></tr>
<tr>
<td>delete()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>esc()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>exists()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>extension()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filename()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filepath&#95;before&#95;wildcards()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Example: alpha/beta/image*.png -&gt; alpha/beta </td></tr>
<tr>
<td>folder()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>folder&#95;before&#95;wildcards()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Example: alpha/beta/image*.png -&gt; alpha/beta </td></tr>
<tr>
<td>has&#95;parent()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>is&#95;absolute()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;folder()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;valid&#95;utf8()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;different&#95;than( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns false if 'this' and 'other' both exist, are the same size, and contain the same bytes. </td></tr>
<tr>
<td>is&#95;newer&#95;than( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;valid&#95;filename&#95;character( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &any_os )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>listing( [filepattern=null:<a href="Core-Library-API#class-OptionalDataType-compound">FilePattern?</a>], &ignore_hidden, &absolute, &omit_path, &files, &folders, &unsorted, &recursive )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Use the filepattern '**' for a recursive listing. </td></tr>
<tr>
<td>listing( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_hidden, &absolute, &omit_path, &files, &folders, &unsorted, &recursive )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>load&#95;as&#95;bytes( &discard_bom )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td>
discard_bom <br>&nbsp;&nbsp;Discard the Byte Order Marker, if it exists.<br></td></tr>
<tr>
<td>load&#95;as&#95;string( [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>matches( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator/( other_filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator/( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator&lt;&gt;( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>parent( [level=1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>print&#95;writer( &append )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="FileIO-Library-API#class-FileReader">FileReader</a></td><td></td></tr>
<tr>
<td>relative&#95;to( base_folder:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>rename( destination:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>resolved()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>save( data:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>save( data:<a href="Core-Library-API#class-String">String</a>, &bom )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>separator()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>split&#95;filepath&#95;and&#95;extension()</td><td>(filepath:String,extension:String)</td><td></td></tr>
<tr>
<td>symlink( target:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td>
Symlinks this File to the target file. Unix-style example: File("/usr/local/bin/cmdlauncher").symlink(File("/opt/myapp/bin/cmd")) </td></tr>
<tr>
<td>timestamp()</td><td><a href="DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
<tr>
<td>timestamp&#95;added()</td><td><a href="DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td>
macOS:  Returns the timestamp of when the file was added to its folder. <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note: Relatively slow; use Files.timestamped(&amp;date&#95;added) for batches.<br>Others: Returns the timestamp of last modification. </td></tr>
<tr>
<td>timestamp&#95;ms()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Returns the last modified time. </td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;File&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>touch()</td><td></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
<tr>
<td>with&#95;destination( destination:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
Uses console-style filename and folder rules to modify a source filepath given a destination filepath. <br><br>File( "folder1/filename1" ).with_destination( File("folder2/filename2") ) -&gt; "folder2/filename2" File( "folder1/filename1" ).with_destination( File("folder2") )           -&gt; "folder2/filename1" File( "folder1/filename1" ).with_destination( File("filename2") )         -&gt; "filename2" File( "filename1" ).with_destination( File("folder2/filename2") )         -&gt; "folder2/filename2" File( "filename1" ).with_destination( File("folder2") )                   -&gt; "folder2/filename1" File( "filename1" ).with_destination( File("filename2") )                 -&gt; "filename2" File( "folder1" ).with_destination( File("folder2/filename2") )           -&gt; "folder2/filename2" File( "folder1" ).with_destination( File("folder2") )                     -&gt; "folder2/folder1" File( "folder1" ).with_destination( File("filename2") )                   -&gt; "filename2" (folder1 renamed to filename2) <br><br>Definitions - path:     .exists and .is_folder - filename: not .exists or (.exists and not .is_folder) </td></tr>
<tr>
<td>with&#95;extension( ext:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
if ext is null or "": <br>&nbsp;&nbsp;Removes any current ".extension".<br>else <br>&nbsp;&nbsp;Removes any current ".extension" and adds ".$"(ext).<br></td></tr>
<tr>
<td>without&#95;extension()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>without&#95;trailing&#95;separator()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
Removes trailing slash on anything except "/" </td></tr>
<tr>
<td>writer( &append )</td><td><a href="FileIO-Library-API#class-FileWriter">FileWriter</a></td><td></td></tr>
</table>


# FileDescriptorIO.rogue
<a name="class-FDReader"><h2>class FDReader</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>stderr()</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
<tr>
<td>stdin()</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>auto_close</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>buffer_position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>fd</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fd:<a href="Core-Library-API#class-Int-primitive">Int</a>, [auto_close=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>buffer&#95;more()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Used by Process which needs to keep buffering from both the stdout and stderr of a process to make sure the process doesn't get blocked. </td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is&#95;open()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( buffer:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


<a name="class-FDWriter"><h2>class FDWriter</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>stdout()</td><td><a href="FileIO-Library-API#class-FDWriter">FDWriter</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>auto_close</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>fd</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fd:<a href="Core-Library-API#class-Int-primitive">Int</a>, [auto_close=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="FileIO-Library-API#class-FDWriter">FDWriter</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( ch:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write( text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# FileListing.rogue
<a name="class-FileListing"><h2>class FileListing</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>callback</td><td>Function(String)</td><td></td></tr>
<tr>
<td>empty_segments</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>filepath_segments</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>filepaths</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>options</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>path_segments</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>pattern</td><td><a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a></td><td></td></tr>
<tr>
<td>pattern_segments</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( folder_or_filepath:<a href="FileIO-Library-API#class-File-compound">File</a>, _pattern:<a href="Core-Library-API#class-OptionalDataType-compound">FilePattern?</a>, options:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td></td><td></td></tr>
<tr>
<td>collect( filename:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>fix( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Without this fix, "**Alpha*" would not match "Source/Alpha.rogue" </td></tr>
</table>


<a name="enum-FileListingOption-OBbitflagsCB"><h2>enum FileListingOption [bitflags]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Categories

<table>
<tr><th>Category</th><th>Value</th><th>Description</th></tr>
<tr>
<td>ABSOLUTE</td><td>1</td><td></td></tr>
<tr>
<td>FILES</td><td>2</td><td></td></tr>
<tr>
<td>FOLDERS</td><td>4</td><td></td></tr>
<tr>
<td>IGNORE_HIDDEN</td><td>8</td><td></td></tr>
<tr>
<td>OMIT_PATH</td><td>16</td><td></td></tr>
<tr>
<td>RECURSIVE</td><td>32</td><td></td></tr>
<tr>
<td>UNSORTED</td><td>64</td><td></td></tr>
</table>


### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="Collection-Library-API#class-FileListingOption">FileListingOption[]</a></td><td></td></tr>
</table>


### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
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
<td>absolute()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>files()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>folders()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>hashcode()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>ignore&#95;hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>omit&#95;path()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator&amp;( flag:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( flag:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>recursive()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>set&#95;absolute( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;files( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;folders( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;ignore&#95;hidden( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;omit&#95;path( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;recursive( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set&#95;unsorted( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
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
<td>unsorted()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
</table>


# FilePattern.rogue
<a name="class-FilePattern-OBcompoundCB"><h2>class FilePattern [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>pattern</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>matches( filepath:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Determines whether or not the given filepath matches the given semi-Unix/Dos-style 'wildcard pattern'.  'pattern' is a regular text string that may contain the following special characters: <br><br>*    - Matches any number of characters but does not match '/' **   - Matches any number of characters including slashes ***/ - Matches any number of characters and a slash or else nothing. ?  - Matches any one character except '/' <br><br>Note: A filepath with a ./ prefix is checked with and without the prefix. </td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;FilePattern&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# FileReader.rogue
<a name="class-CFileReader"><h2>class CFileReader</h2></a>

extends <a href="FileIO-Library-API#class-FileReader">FileReader</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native13</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>buffer_position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>fp()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>open( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( result:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
</table>


<a name="class-FileReader"><h2>class FileReader</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">Reader<<$DataType>></a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-FileReader">FileReader</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>buffer_position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has&#95;another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="FileIO-Library-API#class-FileReader">FileReader</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( this_reader:<a href="FileIO-Library-API#class-FileReader">FileReader</a> )</td><td></td><td></td></tr>
<tr>
<td>open( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>read( result:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>remaining()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Byte[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


# Files.rogue
<a name="class-Files"><h2>class Files</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>base_folder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filepath_set</td><td><a href="Collection-Library-API#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( base_folder:<a href="FileIO-Library-API#class-File-compound">File</a>, pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>init( base_folder:<a href="FileIO-Library-API#class-File-compound">File</a>, pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>init( base_folder:<a href="Core-Library-API#class-String">String</a>, &allow_pattern=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>init( base_folder:<a href="Core-Library-API#class-String">String</a>, pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>init( base_folder:<a href="Core-Library-API#class-String">String</a>, pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>add( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>add( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>any&#95;newer&#95;than( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>copy&#95;to( to_folder:<a href="FileIO-Library-API#class-File-compound">File</a>, &if_newer, &if_different, &verbose, &dry_run )</td><td></td><td></td></tr>
<tr>
<td>count()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>delete( &verbose, &dry_run )</td><td></td><td></td></tr>
<tr>
<td>filepaths()</td><td><a href="Collection-Library-API#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;String,String&gt;&gt;</a></td><td></td></tr>
<tr>
<td>files()</td><td><a href="Collection-Library-API#class-File">File[]</a></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>newest&#95;timestamp&#95;ms()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int64?</a></td><td></td></tr>
<tr>
<td>oldest&#95;timestamp()</td><td><a href="Core-Library-API#class-OptionalDataType-compound">Int64?</a></td><td></td></tr>
<tr>
<td>relative&#95;filepaths()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>relative&#95;files()</td><td><a href="Collection-Library-API#class-File">File[]</a></td><td></td></tr>
<tr>
<td>relative&#95;filepath( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remove( files:<a href="FileIO-Library-API#class-Files">Files</a> )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that. </td></tr>
<tr>
<td>remove( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that. </td></tr>
<tr>
<td>remove( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that. </td></tr>
<tr>
<td>remove( query:Function(String)-&gt;Logical )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that. </td></tr>
<tr>
<td>sync&#95;to( dest_folder:<a href="FileIO-Library-API#class-File-compound">File</a>, &verbose, &keep_unused, &dry_run, &missing_only, &if_newer )</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td>
If 'if_newer' is not specified then files are copied if they are different. </td></tr>
<tr>
<td>timestamped( &date_added )</td><td><a href="Collection-Library-API#class-TimestampedFile">TimestampedFile[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;File[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-File">File[]</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String[]&gt;&gt;()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
</table>


<a name="class-TimestampedFile-OBcompoundCB"><h2>class TimestampedFile [compound]</h2></a>

incorporates <a href="Core-Library-API#class-CommonCompoundMethods-OBaspectCB">CommonCompoundMethods</a>
### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( file:<a href="FileIO-Library-API#class-File-compound">File</a>, timestamp:<a href="DateTime-Library-API#class-Timestamp-compound">Timestamp</a> )</td><td><a href="FileIO-Library-API#class-TimestampedFile-compound">TimestampedFile</a></td><td></td></tr>
</table>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>file</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>timestamp</td><td><a href="DateTime-Library-API#class-Timestamp-compound">Timestamp</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#class-TimestampedFile-compound">TimestampedFile</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>print&#95;to( buffer:<a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>to&lt;&lt;Object&gt;&gt;()</td><td><a href="Core-Library-API#class-BoxedDataType">Boxed&lt;&lt;TimestampedFile&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;String&gt;&gt;()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to&lt;&lt;Variant&gt;&gt;()</td><td><a href="Core-Library-API#class-Variant-compound">Variant</a></td><td></td></tr>
<tr>
<td>type&#95;info()</td><td><a href="Introspection-Library-API#class-TypeInfo">TypeInfo</a></td><td></td></tr>
</table>


# FileWriter.rogue
<a name="class-FileWriter"><h2>class FileWriter</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">Writer<<$DataType>></a>
### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>@native5</td><td>RogueCNativeProperty</td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( _filepath:<a href="Core-Library-API#class-String">String</a>, [append=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>fp()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>on&#95;cleanup()</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="FileIO-Library-API#class-FileWriter">FileWriter</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( this_writer:<a href="FileIO-Library-API#class-FileWriter">FileWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>open( filepath:<a href="Core-Library-API#class-String">String</a>, [append=false:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek&#95;end()</td><td></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int-primitive">Int</a> )</td><td></td><td></td></tr>
<tr>
<td>write( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( ch:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write( data:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


# MutexFile.rogue
<a name="class-MutexFile"><h2>class MutexFile</h2></a>

extends <a href="Core-Library-API#class-Object">Object</a>


### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fd</td><td><a href="Core-Library-API#class-Int-primitive">Int</a></td><td></td></tr>
<tr>
<td>file</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
</table>


### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>on&#95;use()</td><td><a href="FileIO-Library-API#class-MutexFile">MutexFile</a></td><td></td></tr>
<tr>
<td>on&#95;end&#95;use( THISOBJ:<a href="FileIO-Library-API#class-MutexFile">MutexFile</a> )</td><td></td><td></td></tr>
</table>


