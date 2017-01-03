Welcome to the TailFile wiki! -- **Please note **that this information is from the original site where I wrote this article so it has some context based upon that.

# Introduction  
I searched for a good tail utility and noticed there are none implemented in C# and the latest one which has been developed was back in 2006.  I needed a good log tailing utility so I wrote this Console App in C#.
Mine has some additional features:

* Can tail a 5 Gigabyte (or more) file for just the _last_ N bytes you want to see.  Yes, I've tested this on huge files and it is blazing fast, because it opens the file then moves the file pointer backwards to the point in the file you want to see.  It's instant on huge files  (More about this below.)

* Allows you to continually tail any file.  This was the option I really needed.  I wanted to be able to run the utility in a cmd window where it would sit idly and then update any time data was written to my log file. Works great and doesn't eat your processor.  

* Can be used along with other cmd line utilities such as _find_.  If you want to only see lines which have certain strings you can pipe tailFile's output through find and only see those lines (more below).

# Notepad++ / Admin / Windows 7 :
Normally I use Notepad++ to watch files, but recently my work machine was upgraded to Windows 7 and I don't have full admin rights so Notepad++* (currently version 6.3) would tail the file one time and then stop.  It bugged me into writing this utility. 
* This  behavior where it fails to tail the file was supposedly fixed in ver. 6.1.6, but the problem still occurs for me.

# Background   
I am developing a windows svc.  The service writes test info and errors to a log file since there is no UI.  I needed a good command line utility which would allow me to see what the svc is writing to my log file so I wrote this program.  

## ALERT!!! Bug Fix  - Release 1.3.1.0 
1.3.1.0 on 4/30/2013 ### BUG FIX #### Since I am now reading the BOM characters out of the target file, I forgot to include the open for share indicator when opening the FileReader.  That means the app. fails when attempting to open a file that is already in use by another file.  Fail!  I fixed that in version 1.3.1.0 I apologize for any inconvenience.   
Without this fix, if you run this against a file that is being written to by another process (the entire point of tailFile) then you will get an error that you cannot open the file because it is already in use. 
The code fix is as simple as adding one parameter on one line of the code where I open the target file to read the BOM.  Please note that last parameter on the following line. 
Hide   Copy Code
reader = new FileStream(inArgs[0], FileMode.Open, FileAccess.Read, FileShare.ReadWrite);


# Updated To Support Alternate File Formats 

 I've updated the tailFile utility to support three new file formats: 
* Unicode (UTF16)  
* UTF-8
* Big Endian (UTF) 

# Attempt To Determine File Format 
The code now attempts to automatically determine which format the target file (file which will be tailed) is in.
It does so by checking for a BOM (Byte Order Mark): two bytes at the beginning of the file which indicate the file format.
You can see where my code now attempts this in the method : DetermineFileType()
In that method after I open the file I examine the first two bytes.  The code looks like:

    //Check for BOM for unicode file
    if (readBuffer[0] == 255)
    {
        if (readBuffer[1] == 254)
        {
            return filetype.Unicode;
        }
    }
    // check for BOM for UTF8
    if (readBuffer[0] == 239)
    {
        if (readBuffer[1] == 187)
        {
            return filetype.UTF8;
        }
    }
    // check for BOM for BigEndian
    if (readBuffer[0] == 254)
    {
        if (readBuffer[1] == 255)
        {
            return filetype.Big;
        }
    }
    return filetype.ASCII;

# BOM (Byte Order Mark)
You can see that each file format BOM is defined by two chars and it was easy to do this check, even though it is a bit of a brute-force method to do so.   If none of the two-byte BOMs are found, then I simply drop back to ASCII mode.   
If you examine the entire listing for the method, you'll also see if any exception is thrown then I drop back to ASCII mode.   

# Why Am I Determining File Format?
The entire reason I determine the file format is because it was reported that my tailFile utility didn't work with Unicode format.  It did work, however, the output looked incorrect.  When you examine the image below, you'll see that upon output, tailFile previously would print the actual char (ASCII) and then print the empty byte as a char (white-space) also.  

# Unicode: The Problem Shown In the Image No Longer Occurs   
 ![tailfile double byte](http://raddev.us/images/github/tailfile1.png)
## Conversion of Bytes Is Only For Console Output : Little Impact 
Once I determine the file format I simply convert the bytes for output to the Console.  Since this is just for output there is very little impact and even if it fails to determine the file format tailFile will still continue to output the bytes.

# Brute-Force Method For Determining File Format Doesn't Always Work
While testing and researching I found that the brute-force method for determining the file format doesn't always work.  Why not?  It is reported that some files which may be in Unicode, UTF8 or Big Endian format may not contain the BOM.  If they do not then tailFile will fall back to ASCII.

 In an effort to resolve this issue I now allow the user to force tailFile to convert the output to his/her choice simply by adding a string representing a file format on the command line.

This allows the user to force tailFile into a specific file format, even if the target file does not contain the BOM.

The following are the strings that can be used on the command line (examples of full command line below).
* Unicode = uni 
* UTF8 = utf 
* Big Endian = big  

# New Version Still Works With Original Arguments 
However, I have insured that the changes to the arguments still allow all command lines which worked in the previous version (1.2.0.0) will still work. 

# Using the tailFile Utility
Here are some sample command lines to show you how to run the utility. 

**Usage:** tailFile <filename> <numberOfBytesToDisplay> [filetype] [-c]ontinue tailing 

`tailFile c:\test\mydata.dat 500` // displays the last 500 bytes of the file and exits 

`tailFile c:\test\mydata.dat 500 utf ` // forces the format to UTF8 mode - displays the last 500 bytes of the file and exits 

`tailFile c:\test\mydata.dat 500 uni` // forces the format to Unicode mode - displays the last 500 bytes of the file and exits

`tailFile c:\test\mydata.dat 500 big` // forces the format to Big Endian mode - displays the last 500 bytes of the file and exits

`tailFile c:\test\mydata.dat 500 uni -c` // forces Unicode mode displays the last 500 bytes of the file and continues to tail

`tailFile c:\test\mydata.dat 500 -c` // displays the last 500 bytes of the file and continues to tail

`tailFile c:\test\mydata.dat 500 -c | find /I "test"`  // display only lines where "test" is found, continue

**Note**: The last two arguments denoted in the [ ] (square brackets) are optional. You can have one or the other, neither or both.  However, if you have both, the [filetype] must come first.
 
# Starting the Utility Without Any Arguments Provides Sample Command-Lines 
 ![start with no params](http://raddev.us/images/github/tailfile2.png)

To stop the program when continually tracing do one of the following: 
* `CTRL-C` 
* `q <ENTER>`

# Entire Program, Less Than 200 Lines
The entire program is less than 200 lines, so I'll reproduce it below, but first I'll provide some explanation about how it works and code snippets as examples as I explain. 
Basically, it implements a timer which checks the size of the file.  If the file has not changed you'll see nothing.  However, if the file size has changed it will display those last bytes which were written (since last checking).

# Starting The Program
The code will only run if it is supplied with 2 or 3 arguments.  If you supply less or more you will see an error message and a usage statement showing you how to use the program.
That code is handled in the main program loop as a switch statement.

# Providing Two Arguments Runs DisplayBytes()
The `DisplayBytes()` method does the following:

**1.** grabs the number of bytes you want to read from the arguments

**2.** Opens a filestream (name of file provided in args) using a filemode (bold in snippet below)  which allows other processes to still access (read/write) the file while tailFile is accessing the file.  This is very important because we only want to read bytes for display and we do not want to interrupt other processes which are writing to the file. 
Hide   Copy Code
fs = new FileStream(args[0], FileMode.Open, FileAccess.Read, FileShare.ReadWrite);

**3.** After we open the file then we want to make sure that we are not attempting to read more bytes (args value) from the file than actually exist in the file, so I do that with the one line of code shown in the snippet below.  This line uses the ternary operator to do a comparison of numberOfBytesToDisplay to the file.Length. If number of bytes to display is less then it uses that value, if it is equal to or greater than the size of the file then it uses the file length to determine the number of bytes to display.

     `numberOfBytesToDisplay = numberOfBytesToDisplay < fs.Length ? numberOfBytesToDisplay : fs.Length;`

**4.** Next the program seeks backwards (notice the -numberOfBytesToDisplay passed in to Seek() ) through the file to the place where the first byte we want to read is and then reads the bytes into a buffer.  

     `fs.Seek(-numberOfBytesToDisplay, SeekOrigin.End);`

      `fs.Read(buf, 0, (int)numberOfBytesToDisplay);`


All of the code is wrapped in a `try...catch` in case any exception is thrown it will display an error and call `ExitProc()`. ` ExitProc() `displays a message and makes sure the main wait loop (Do...While) is exited by killing the process.

# Why ExitProc ()? 
ExitProc method is necessary because this is a Console App and I use the ReadLine() method to cause the process to continue.  ExitProc() gives me a way to provide an error message to the user before closing and then to kill the process using the System.Diagnostics library (MS C# core).

# Continuous Tail, Timer and UpdateDisplayBytes()
When you provide a third argument to the program of -c then the program will start a timer which runs every 500ms.  I have tested this and because it only checks to see if there is a change to the file it does not cause the program to eat your processor. 

# Timer Elapsed Method
When the timer elapses it checks to see if the file has changed with the following line of

     `if (checkedSize > currentFileSize)`

If the file size has not changed, then nothing is done.  It's very efficient so your processor isn't eaten up, even though there is a timer running.

Finally, if the file has changed, the D`isplayUpdateBytes()` simply checks the number of bytes the file has increased since it last checked and then it writes those bytes to the console.  Simple as that.

Try it out, I think it works well and it's helping me watch my Windows service. 