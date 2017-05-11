# Credits
> I've learned a lot from scripts by Rob van der Woude  
> [Rob van der Woude's Scripting Pages](www.robvanderwoude.com)  
> In particular, these pages  
> * http://www.robvanderwoude.com/vbstech_databases_access.php
> * http://www.robvanderwoude.com/vbstech_files_zip.php  


# Context
***
Windows

# Purpose 
vbscript, easy to use (few arguments), to extract from compressed folder only those files that meet the specified criteria.  

# Criteria  
Following criteria can be set to select the files to be extracted:
* Size: limit that not should be exceeded by the file size (uncompressed size)  
* Type: file extensions to extract (or not, see later, when I'm not dead before completing :grimacing: )  
    > (file type selection by file header information would be more reliable,  
    > but a list with type header specifications is required and  
    > probably extraction has to be done before reading a file header is even possible)


# Why  
I needed a way to list  the contents of compreesed folders (including the paths inside the folder) and to extract only file items meeting criteria with preserving the path information relative to the base/root of the compressed folder.
Since I have to process compressed folder on machine without any suitable software, and installation is no option, using the buildin windows commands is what's left.

# Log
A log is created at the beginninbg of the script and updated during the execution.  
The log contains information about the archive/compressed folder from which files will be extracted and the destination of the extraction.  

For each file item in the archive/compressed folder the lof contains follwing information:  
* the path to the item related to the acrchive/compressed folder as root, and therefore also tot the extraction root folder  
* the uncompressed size  
* the full qualified file system path to the extracted file when extracted, when not extracted specification reason why not

# How to use  
C:\Windows\System32\cscript [path to script]\unzip.vbs Compressed_Folder Extraction_Destination  
    [/MSB:max_filesize_bytes] [/FEF:"reg_exp_extension_filter"] [/FO]  
>     When the optional argument 'MSB' not is used or set to '0' (zero), ther is no filter on file size  
  
>     The '/FO' optional argument determines that files having an extension meeting  
>     the extension filter will **NOT** be extracted  


samples (Fictional paths and files):  
    sample 1:  
>     C:\Windows\System32\cscript c:\Users\abc.home\Documents\unzip.vbs  
>     "\\srv_loc\archives\Users\bcd\books.tmp" "\\bcd.home\family\Users\HSP\Documents\test_unzip"  
>     /MSB:1000000 /FEF:"(^ACCDB$)|(^XLSX$)|(^TXT$)" /FO

    The script wil attempt to extract from "\\srv_loc\archives\Users\bcd\books.tmp" all files with a size not exceeding  
    1000000 bytes and not having the extensions ACCDB, XLSX or TXT (the /FO option)  
  
sample 2
>     C:\Windows\System32\cscript c:\Users\abc.home\Documents\unzip.vbs  
>     "\\srv_loc\archives\Users\bcd\books.tmp" "\\bcd.home\family\Users\HSP\Documents\test_unzip"  
>     /MSB:1000000 /FEF:"(^ACCDB$)|(^XLSX$)|(^TXT$)" /FO

    The script wil attempt to extract from "\\srv_loc\archives\Users\bcd\books.tmp" all files with a size not exceeding  
    1000000 bytes and not having the extensions ACCDB, XLSX or TXT (the /FO option)