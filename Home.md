# Welcome to the PDF-util wiki!
PDF-util is designed for compiling final EPQ projects. If your work is split across many different files and file types, this application should make it much easier to produce the final PDF file required for submission. If you only have 1 file for all your work or are comfortable merging everything into Word and converting that document, then this application is surplus to your requirements. However, for projects distributed across lots of files, this will make the task a lot easier.
I have tried to make the application as easy to use as possible. As I designed and developed this in just over a day, it is not the most user-friendly, especially in the absence of any documentation. This guide explains how to set up for using PDF-util and will also walk you through using it as you will need to use the Command Line/Terminal. That said, only basic usage is required and everything will be explained and demonstrated herein.
## Prerequisites: 
> ### Installation of Java
> > Java 17 or above is required to run the program. Java is distributed weirdly and most consumer downloads seem to take you to Java 8. For this application, we will install JDK 17. Technically this is for developers however, the installer provides a recent enough JRE (Java Runtime) for this application and sets up everything you need. Installation is similar on both Windows and macOS and tutorials exist online so I shall link to these to make this documentation shorter.
>>* Windows: https://java.tutorials24x7.com/blog/how-to-install-java-17-on-windows
>>* macOS: https://java.tutorials24x7.com/blog/how-to-install-java-17-on-mac
>>In both of these tutorials, you should only go as far as checking your java version in Command Prompt/Terminal after installation. After this, there are some troubleshooting steps that will hopefully not be needed. The final section "Getting started with Java - Hello World' is surplus to requirements to use PDF-util.
> ### Setting up ConvertAPI
>> PDF-util leans heavily on ConvertAPI for its conversions. Everything that is not an image is converted using the ConvertAPI service, allowing the application to work with all Office 365 and iWork (Pages, etc) documents. ConvertAPI provides a limited amount of free processing time, this is enough to convert a large number of files, however not enough that I can create one account and provide it to everyone. You can sign up for a free account at https://www.convertapi.com/a/signup and this should be enough for your project. As the application is further tested, I may add a provision for using multiple accounts at once to provide more processing capacity for very large projects. The API doesn't require verification of accounts or need you to add any payment information, so creating multiple accounts if required is technically possible. To use PDF-util you will need the API secret provided by ConvertAPI as this enables the use of the API's file conversion service.
> ### Formatting of documents
>> Within a folder, the program scans files and folders in alphabetical order. When it finds a folder, this folder will be fully explored before returning to where it was found and moving down the alphabet.
>>For example the following arrangement of files

>>![](https://i.ibb.co/RYQYJKT/Screen-Shot-2022-03-01-at-19-18-29.png) 

>>is processed in the following order by the program (ignoring ".DS-Store" files)

>>![](https://i.ibb.co/XjybqS9/Screen-Shot-2022-02-16-at-14-46-50.png)

>>From this, you can hopefully see how your folders would be processed by the program. To guarantee a particular (not just alphabetic) order of files in the final PDF, number folders and files accordingly. The alphabetical order also applies to finding folders. This means that while a folder will be fully explored first, before returning to its parent, the folder may not necessarily be the first thing encountered, unless your files & folders are ordered as such.

>> To ensure useful and clear formatting in the final PDF, it may be worth adding a word document at the start of each folder containing a 'Heading 1' stating the section title. This would be especially useful in folders with many images (evidencing something).

>> Document styles (Headings, etc) from word processors are transferred to the PDF that is created and make the formatting of your final document very clear. If you haven't already used these styles in your project, I would recommend it. 

>> If images need titles that are not in the image itself, use either an index at the start of the section (made in Word/Pages) or add subtitle documents in between each image in the folder so that your final document has a good format.

### Downloading PDF-Util
From the 'releases' tab on this GitHub repository, download the latest (topmost) .jar file.

# Using the program - Operating System-specific Instructions:
Once you have completed all prerequisite steps, you are ready to run the program. You will use the terminal/command prompt to interact with the program. Unless you have studied Computer Science, you are unlikely to have used this before. Fortunately, it is not too complicated!
## Instructions for all Operating Systems
* Set up your folders and files as required (following the ideas set out above).
* Download the latest PDF-Util.jar file. Save it to your downloads folder.
* ****BACKUP YOUR EPQ FOLDER, ONLY RUN THIS PROGRAM ON A COPY OF YOUR FILES TO PREVENT ACCIDENTAL DATA LOSS****
## Windows
* Open the 'Command Prompt' application.
* Open multiple 'File Explorer' windows, one in your downloads folder, one containing the main folder for your EPQ.
* In 'Command Prompt' type the following `java -jar ` and then 'drag and drop' the PDF-Util.jar file from File Explorer into the Command Prompt window. Press the 'Enter' key on your keyboard.
* PDF-Util will start, you will be prompted to enter some information:
> * The folder to convert. Here do the same as for the PDF-Util.jar file, but instead drag and drop your main EPQ folder into the Command Prompt. Press Enter.
> * Copy and paste (using right-click) the ConvertAPI key you created earlier into Command Prompt when prompted by the program. Press Enter.
> * Finally, enter the desired name of your final PDF document when prompted, and press enter.
> * The program will provide some progress updates, and will notify you of its completion.
## MacOS

