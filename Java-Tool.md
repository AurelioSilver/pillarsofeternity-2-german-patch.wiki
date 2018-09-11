To run the java tool use either 
* Eclipse and the java sdk 
* or only the java sdk and run java and javac from console.


First: Change paths to your System in Cleanup.java in the lines 45, 48, 51 and the language you want to format with enhanced user interface. Missing output directories are created on the fly.


Compile the tool on the console with java 8 or java 10. Pathes and java version need to be modified for your system
> c:\Repositories\pillarsofeternity-2-german-patch\translation_helper\PoE2 - eclipse project text normalisierer\src>"c:\Program Files (x86)\Java\jdk1.8.0_161\bin\javac.exe" -encoding utf8 .\base\Cleanup.java .\base\StringtableFile.java .\base\package-info.java

> c:\Repositories\pillarsofeternity-2-german-patch\translation_helper\PoE2 - eclipse project text normalisierer\src>"c:\Program Files\Java\jdk-10.0.2\bin\javac.exe" -encoding utf8 -cp "../lib.*" .\base\Cleanup.java .\base\StringtableFile.java .\base\package-info.java --add-modules java.xml.bind


> c:\Repositories\pillarsofeternity-2-german-patch\translation_helper\PoE2 - eclipse project text normalisierer\src>cd ..
> c:\Repositories\pillarsofeternity-2-german-patch\translation_helper\PoE2 - eclipse project text normalisierer>java -cp "src;lib/*" base.Cleanup

Hint: The java compiler does not allow a Byte Order Mark in the file Cleanup.java If it fails with some encoding message change the files to „UTF-8 no bom“ in a usefull editor (programmers notepad 2, etc.). 