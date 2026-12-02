It's a <span style="color:rgb(216, 203, 251)">CLI tool/client software</span> for connecting to Snowflake. It's a <span style="color:rgb(216, 203, 251)">terminal-based tool to interact with our Snowflake database</span> without web-based Snowflake.
# Supported commands
## PUT
Uploads one or more data files <span style="color:rgb(216, 203, 251)">from a local file system onto an internal stage</span>.
- PUT can <span style="color:rgb(216, 203, 251)">upload files to all 3 types of internal stages</span>.
- It <span style="color:rgb(216, 203, 251)">doesn't support uploading files to external stages</span>.
- It <span style="color:rgb(216, 203, 251)">skips any file that is already present</span> at the target location.
- PUT uploads files in parallel by default.
- PUT <span style="color:rgb(216, 203, 251)">compresses the file before it is uploaded</span> to the stage.
- PUT <span style="color:rgb(216, 203, 251)">encrypts files during upload</span>.
- `OVERWRITE=TRUE`parameter can be used to replace existing files in the stage.
![[Pasted image 20261125195202.png]]
## GET
GET <span style="color:rgb(216, 203, 251)">downloads one or more data files to our local file system</span> from an internal stage.
- It can <span style="color:rgb(216, 203, 251)">download files from all 3 types of internal stages</span>.
- It doesn't support downloading files from external stages.
- It <span style="color:rgb(216, 203, 251)">doesn't compress or uncompress the file</span> before it is downloaded.
- <span style="color:rgb(216, 203, 251)">Files are downloaded in parallel</span> by default with GET.
![[Pasted image 20261125195612.png]]
## REMOVE
REMOVE <span style="color:rgb(216, 203, 251)">removes one or more data files</span> from the stage.
- REMOVE can remove files to all 3 types of internal stages.
- REMOVE can remove files from external stages.
- REMOVE can be abbreviated as RM.