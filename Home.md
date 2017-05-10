# Context
***
Windows filesystem  
SAS Enterprise Guide  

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
For some years my colleagues and I are developping EG (SAS Enterprise guide) projects, programs and macro's.  
Macros are often called from other macros and programs. But all these objects appear to be constantly subject to change, resulting in sequential versions. And so it is not always clear which version of a macro is called from various versions of another macro or from a program.  

This problem can be solved partly by correct, full and up to date documentation. But when modifying a macro or a program, it is also often necessary to quickly see what other macros and programs are affected by this modification.

To the best of our knowledge, SAS does not offer a solution for this yet. So we try to make that solution ourselves.  
For this we initially need an overview of all code in all projects and macros stored outside projects.  
From there, we can retrieve all defined macros with the location where they are stored, date and time stamps, and the type (embedded in project, code generated bij point&click, of external). Once the name and other properties of all defined macros are known, we can see which macros are called from which program or macro.  

Over the years, in the absence of disk space, we have compressed multiple projects together with any accompanying directories, eg for output, but also directories containing external macro's. However, to search for it, there must be access to certain extracted files.

EG projects are in fact also compressed folders, with an XML file that contains the full project scope, and subfolders for each object in the project. In order to be able to identify embedded code is some file in the EG file (extension '.egp'), we need to extract certain files from the EG file.

And that's why I need the script.  

# Log
A log is created at the beginninbg of the script and updated during the execution.  
The log contains information about the archive/compressed folder from which files will be extracted and the destination of the extraction.  

For each file item in the archive/compressed folder the lof contains follwing information:  
* the path to the item related to the acrchive/compressed folder as root, and therefore also tot the extraction root folder  
* the uncompressed size  
* the full qualified file system path to the extracted file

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
