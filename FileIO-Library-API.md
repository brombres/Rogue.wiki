<a name="FileIO"><h1>FileIO</h1></a>

## File.rogue
<a name="class-File-OBcompoundCB"><h3>class File [compound]</h3></a>


#### Global Methods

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


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>abs()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>character_writer()</td><td><a href="IO-Library-API#class-CharacterToUTF8ByteWriter">CharacterToUTF8ByteWriter</a></td><td></td></tr>
<tr>
<td>contains_wildcards()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>conventional_filepath()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>crc32()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>create_folder()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Creates the specified folder along with intermediate foldersif necessary.  Returns 'true' on success or if the filepathalready exists as a folder.  Returns 'false' on failure to</td></tr>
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
<td>filepath_before_wildcards()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Example: alpha/beta/image*.png -&gt; alpha/beta</td></tr>
<tr>
<td>folder()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>folder_before_wildcards()</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Example: alpha/beta/image*.png -&gt; alpha/beta</td></tr>
<tr>
<td>has_parent()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_absolute()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_folder()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_valid_utf8()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>reader()</td><td><a href="FileIO-Library-API#class-FileReader">FileReader</a></td><td></td></tr>
<tr>
<td>resolved()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>separator()</td><td><a href="Core-Library-API#class-Character-primitive">Character</a></td><td></td></tr>
<tr>
<td>size()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>split_filepath_and_extension()</td><td>(filepath:String,extension:String)</td><td></td></tr>
<tr>
<td>timestamp_ms()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td>
Returns the last modified time.</td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;File&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>without_extension()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>without_trailing_separator()</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
Removes trailing slash on anything except "/"</td></tr>
<tr>
<td>appending( suffix:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
"filename.png".appending("@2x") -&gt; "filename@2x.png""filename.png".appending(null) -&gt; "filename.png"</td></tr>
<tr>
<td>common_folder( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>contains( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if this folder contains a file with the given pattern.</td></tr>
<tr>
<td>copy_to( destination:<a href="FileIO-Library-API#class-File-compound">File</a>, &if_different, &if_newer, &dry_run, &verbose, &ignore_hidden )</td><td><a href="#class-OptionalDataType-compound">Int32?</a></td><td>
Copies a file or the contents of a folder to a specified file or folder.Returns the count of files copied or null on an error.</td></tr>
<tr>
<td>is_newer_than( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_valid_filename_character( ch:<a href="Core-Library-API#class-Character-primitive">Character</a>, &any_os )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>listing( filepattern:<a href="#class-OptionalDataType-compound">FilePattern?</a>, &ignore_hidden, &absolute, &omit_path, &files, &folders, &unsorted, &recursive )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td>
Use the filepattern '**' for a recursive listing.</td></tr>
<tr>
<td>listing( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_hidden, &absolute, &omit_path, &files, &folders, &unsorted, &recursive )</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>load_as_bytes( &discard_bom )</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td>
discard_bom<br>&nbsp;&nbsp;Discard the Byte Order Marker, if it exists.<br></td></tr>
<tr>
<td>load_as_string( [encoding=StringEncoding.AUTODETECT:<a href="Core-Library-API#enum-StringEncoding">StringEncoding</a>] )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator/( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator/( other_filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator/( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Returns true if 'this' and 'other' both exist, are the same size, and have the same CRC32.</td></tr>
<tr>
<td>parent( [level=1:<a href="Core-Library-API#class-Int32-primitive">Int32</a>] )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>print_writer( &append )</td><td><a href="IO-Library-API#class-PrintWriter-aspect">PrintWriter</a></td><td></td></tr>
<tr>
<td>relative_to( base_folder:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
<tr>
<td>rename( destination:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>save( data:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>save( data:<a href="Core-Library-API#class-String">String</a>, &bom )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>symlink( target:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td>
Symlinks this File to the target file.Unix-style example: File("/usr/local/bin/cmdlauncher").symlink(File("/opt/myapp/bin/cmd"))</td></tr>
<tr>
<td>with_destination( destination:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
Uses console-style filename and folder rules to modify a source filepathgiven a destination filepath.<br><br>File( "folder1/filename1" ).with_destination( File("folder2/filename2") ) -&gt; "folder2/filename2"File( "folder1/filename1" ).with_destination( File("folder2") )           -&gt; "folder2/filename1"File( "folder1/filename1" ).with_destination( File("filename2") )         -&gt; "filename2"File( "filename1" ).with_destination( File("folder2/filename2") )         -&gt; "folder2/filename2"File( "filename1" ).with_destination( File("folder2") )                   -&gt; "folder2/filename1"File( "filename1" ).with_destination( File("filename2") )                 -&gt; "filename2"File( "folder1" ).with_destination( File("folder2/filename2") )           -&gt; "folder2/filename2"File( "folder1" ).with_destination( File("folder2") )                     -&gt; "folder2/folder1"File( "folder1" ).with_destination( File("filename2") )                   -&gt; "filename2" (folder1 renamed to filename2)<br><br>Definitions- path:     .exists and .is_folder- filename: not .exists or (.exists and not .is_folder)</td></tr>
<tr>
<td>with_extension( ext:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td>
if ext is null or "":<br>&nbsp;&nbsp;Removes any current ".extension".<br>else<br>&nbsp;&nbsp;Removes any current ".extension" and adds ".$"(ext).<br></td></tr>
<tr>
<td>writer( &append )</td><td><a href="FileIO-Library-API#class-FileWriter">FileWriter</a></td><td></td></tr>
</table>


## FileDescriptorIO.rogue
<a name="class-FDReader"><h3>class FDReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>stderr()</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
<tr>
<td>stdin()</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>auto_close</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer_position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>fd</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fd:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [auto_close=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>buffer_more()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Used by Process which needs to keep buffering from both the stdout and stderr of a processto make sure the process doesn't get blocked.</td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_open()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="FileIO-Library-API#class-FDReader">FDReader</a></td><td></td></tr>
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


<a name="class-FDWriter"><h3>class FDWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>stdout()</td><td><a href="FileIO-Library-API#class-FDWriter">FDWriter</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>auto_close</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>fd</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( fd:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, [auto_close=true:<a href="Core-Library-API#class-Logical-primitive">Logical</a>] )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="FileIO-Library-API#class-FDWriter">FDWriter</a></td><td></td></tr>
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
<td>write( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( ch:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write( text:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## FileListing.rogue
<a name="enum-FileListingOption-OBbitflagsCB"><h3>enum FileListingOption [bitflags]</h3></a>


#### Categories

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


#### Global Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>categories</td><td><a href="#class-ListDataType">FileListingOption[]</a></td><td></td></tr>
</table>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( name:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>create( value:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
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
<td>is_absolute()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_files()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_folders()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_ignore_hidden()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_omit_path()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_recursive()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>is_unsorted()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>name()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator!()</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>operator?()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Int32>>()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="Core-Library-API#class-Object">Object</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>operator&( flag:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>operator|( flag:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td><a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a></td><td></td></tr>
<tr>
<td>set_is_absolute( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_files( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_folders( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_ignore_hidden( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_omit_path( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_recursive( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>set_is_unsorted( setting:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
</table>


<a name="class-FileListing"><h3>class FileListing</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>_listing( folder:<a href="FileIO-Library-API#class-File-compound">File</a>, collector:Function(String) )</td><td></td><td></td></tr>
</table>


#### Properties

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


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( folder_or_filepath:<a href="FileIO-Library-API#class-File-compound">File</a>, _pattern:<a href="#class-OptionalDataType-compound">FilePattern?</a>, options:<a href="FileIO-Library-API#enum-FileListingOption-bitflags">FileListingOption</a> )</td><td></td><td></td></tr>
<tr>
<td>collect( filename:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>fix( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td>
Without this fix, "**Alpha*" would not match "Source/Alpha.rogue"</td></tr>
</table>


## FilePattern.rogue
<a name="class-FilePattern-OBcompoundCB"><h3>class FilePattern [compound]</h3></a>


#### Global Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>create( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a></td><td></td></tr>
</table>


#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>pattern</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>description()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::Object>>()</td><td><a href="#class-BoxedDataType">Boxed&lt;&lt;FilePattern&gt;&gt;</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>matches( filepath:<a href="Core-Library-API#class-String">String</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
Determines whether or not the given filepath matches the givensemi-Unix/Dos-style 'wildcard pattern'.  'pattern' is aregular text string that may contain the following specialcharacters:<br><br>*    - Matches any number of characters but does not match '/'**   - Matches any number of characters including slashes***/ - Matches any number of characters and a slash or else nothing.?  - Matches any one character except '/'<br><br>Note: A filepath with a ./ prefix is checked with and without the prefix.</td></tr>
<tr>
<td>operator==( other:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>_matches( filepath:<a href="Core-Library-API#class-String">String</a>, f0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, fcount:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, pattern:<a href="Core-Library-API#class-String">String</a>, p0:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, pcount:<a href="Core-Library-API#class-Int32-primitive">Int32</a>, &ignore_case )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td>
f0     - starting index in filepathfcount - remaining filepath countp0     - starting index in patternpcount - remaining pattern count</td></tr>
</table>


## FileReader.rogue
<a name="class-FileReader"><h3>class FileReader</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-ReaderOAOA$DataTypeCACA-OBaspectCB">class Reader<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer_position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>count</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( _filepath:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>fp()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>has_another()</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>on_end_use()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="FileIO-Library-API#class-FileReader">FileReader</a></td><td></td></tr>
<tr>
<td>peek()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>read()</td><td><a href="Core-Library-API#class-Byte-primitive">Byte</a></td><td></td></tr>
<tr>
<td>remaining()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>to<<Rogue::Byte[]>>()</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>on_end_use( this_reader:<a href="FileIO-Library-API#class-FileReader">FileReader</a> )</td><td></td><td></td></tr>
<tr>
<td>open( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>read( result:<a href="Collection-Library-API#class-Byte">Byte[]</a>, limit:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
</table>


## Files.rogue
<a name="class-Files"><h3>class Files</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Manages a set of filepath strings.
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>base_folder</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>filepath_set</td><td><a href="#class-TableKeyTypeValueType">[String:String]</a></td><td></td></tr>
</table>


#### Methods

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
<td>count()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>filepaths()</td><td><a href="#class-TableValuesIteratorKeyTypeValueType-compound">TableValuesIterator&lt;&lt;String,String&gt;&gt;</a></td><td></td></tr>
<tr>
<td>files()</td><td><a href="#class-ListDataType">File[]</a></td><td></td></tr>
<tr>
<td>newest_timestamp_ms()</td><td><a href="#class-OptionalDataType-compound">Int64?</a></td><td></td></tr>
<tr>
<td>oldest_timestamp()</td><td><a href="#class-OptionalDataType-compound">Int64?</a></td><td></td></tr>
<tr>
<td>relative_filepaths()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>relative_files()</td><td><a href="#class-ListDataType">File[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::File[]>>()</td><td><a href="#class-ListDataType">File[]</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String>>()</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>to<<Rogue::String[]>>()</td><td><a href="Collection-Library-API#class-String">String[]</a></td><td></td></tr>
<tr>
<td>add( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>add( pattern:<a href="Core-Library-API#class-String">String</a>, &ignore_hidden=true, &include_folders )</td><td></td><td></td></tr>
<tr>
<td>any_newer_than( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>contains( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>copy_to( to_folder:<a href="FileIO-Library-API#class-File-compound">File</a>, &if_newer, &if_different, &verbose, &dry_run )</td><td></td><td></td></tr>
<tr>
<td>delete( &verbose, &dry_run )</td><td></td><td></td></tr>
<tr>
<td>get( index:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>relative_filepath( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>remove( files:<a href="FileIO-Library-API#class-Files">Files</a> )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that.</td></tr>
<tr>
<td>remove( pattern:<a href="FileIO-Library-API#class-FilePattern-compound">FilePattern</a> )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that.</td></tr>
<tr>
<td>remove( pattern:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that.</td></tr>
<tr>
<td>remove( query:Function(String)-&gt;Logical )</td><td></td><td>
Removes files from this listing but not from the filesystem - use delete() for that.</td></tr>
<tr>
<td>sync_to( dest_folder:<a href="FileIO-Library-API#class-File-compound">File</a>, &verbose, &keep_unused, &dry_run, &missing_only, &if_newer )</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td>
If 'if_newer' is not specified then files are copied if they are different.</td></tr>
</table>


## FileWriter.rogue
<a name="class-FileWriter"><h3>class FileWriter</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>

incorporates <a href="IO-Library-API#class-WriterOAOA$DataTypeCACA-OBaspectCB">class Writer<<$DataType>> [aspect]</a>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>buffer</td><td><a href="Collection-Library-API#class-Byte">Byte[]</a></td><td></td></tr>
<tr>
<td>error</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>filepath</td><td><a href="Core-Library-API#class-String">String</a></td><td></td></tr>
<tr>
<td>position</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init()</td><td></td><td></td></tr>
<tr>
<td>init( _filepath:<a href="Core-Library-API#class-String">String</a>, append:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td></td><td></td></tr>
<tr>
<td>close()</td><td></td><td></td></tr>
<tr>
<td>flush()</td><td></td><td></td></tr>
<tr>
<td>fp()</td><td><a href="Core-Library-API#class-Int64-primitive">Int64</a></td><td></td></tr>
<tr>
<td>on_cleanup()</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="FileIO-Library-API#class-FileWriter">FileWriter</a></td><td></td></tr>
<tr>
<td>position()</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>reset()</td><td></td><td></td></tr>
<tr>
<td>seek_end()</td><td></td><td></td></tr>
<tr>
<td>on_end_use( err:<a href="Core-Library-API#class-Exception">Exception</a> )</td><td><a href="Core-Library-API#class-Exception">Exception</a></td><td></td></tr>
<tr>
<td>on_end_use( this_writer:<a href="FileIO-Library-API#class-FileWriter">FileWriter</a> )</td><td></td><td></td></tr>
<tr>
<td>open( filepath:<a href="Core-Library-API#class-String">String</a>, append:<a href="Core-Library-API#class-Logical-primitive">Logical</a> )</td><td><a href="Core-Library-API#class-Logical-primitive">Logical</a></td><td></td></tr>
<tr>
<td>seek( pos:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>skip( n:<a href="Core-Library-API#class-Int32-primitive">Int32</a> )</td><td></td><td></td></tr>
<tr>
<td>write( bytes:<a href="Collection-Library-API#class-Byte">Byte[]</a> )</td><td></td><td></td></tr>
<tr>
<td>write( ch:<a href="Core-Library-API#class-Byte-primitive">Byte</a> )</td><td></td><td></td></tr>
<tr>
<td>write( data:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
</table>


## MutexFile.rogue
<a name="class-MutexFile"><h3>class MutexFile</h3></a>

extends <a href="Core-Library-API#class-Object">Object</a>


Useful when a re-entrant program needs a mutex - for example a CGI programthat is invoked multiple times concurrently.<br><br>USAGE<br>&nbsp;&nbsp;uses FileIO/MutexFile<br><br>&nbsp;&nbsp;use MutexFile("Mutex")<br>&nbsp;&nbsp;&nbsp;&nbsp;... # do other stuff<br>&nbsp;&nbsp;endUse<br>
#### Properties

<table>
<tr><th>Name</th><th>Type</th><th>Description</th></tr>
<tr>
<td>fd</td><td><a href="Core-Library-API#class-Int32-primitive">Int32</a></td><td></td></tr>
<tr>
<td>file</td><td><a href="FileIO-Library-API#class-File-compound">File</a></td><td></td></tr>
</table>


#### Methods

<table>
<tr><th>Signature</th><th>Return Type</th><th>Description</th></tr>
<tr>
<td>init( file:<a href="FileIO-Library-API#class-File-compound">File</a> )</td><td></td><td></td></tr>
<tr>
<td>init( filepath:<a href="Core-Library-API#class-String">String</a> )</td><td></td><td></td></tr>
<tr>
<td>on_use()</td><td><a href="FileIO-Library-API#class-MutexFile">MutexFile</a></td><td></td></tr>
<tr>
<td>on_end_use( THISOBJ:<a href="FileIO-Library-API#class-MutexFile">MutexFile</a> )</td><td></td><td></td></tr>
</table>


