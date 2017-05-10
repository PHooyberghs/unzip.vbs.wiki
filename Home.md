# Context
***
Windows filesystem  
SAS Enterprise Guide  

# Purpose 
vbscript, easy to use (few arguments), to extract from compressed folder only those files that meet the specified criteria.  

# Criteria  
Following criteria can be set to select the files to be extracted:
* Size: limit that not should be exceeded by the file size (still to be checked: compressed size of uncompressed size)  
* Type: file extensions to extract (or not, see later, when I'm not dead before completing :-))  
*             (file type selection by file header information would be more reliable, but a list with type header  
*             specifications is required and probably extraction has to be done before reading a file header is even  
*             possible)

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

Still to be added:
# How to use