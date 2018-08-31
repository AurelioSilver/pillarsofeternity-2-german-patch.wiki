# Strippen aller xml Tags mit XLST und saxon.

Relative Pfade wollten mir nicht gelingen, aber ich denke das ist einfach anzupassen, file:///c:/users usw. kann man da ebenso eintragen.

``` xml
<xsl:stylesheet version="2.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
        <xsl:output method="xml" omit-xml-declaration="yes"/>
        <xsl:template match="/">
                <xsl:for-each select="collection(concat('file:///home/xar/gitrepos/poe_translation/', '?select=*.stringtable;recurse=yes'))">
                <xsl:variable name="newPath"><xsl:value-of select="replace(base-uri(), 'poe_translation', 'poe_translation_bare')" /></xsl:variable>
                <xsl:result-document href="{$newPath}">
                        <xsl:for-each select="/StringTableFile/Entries/Entry">
                                <xsl:value-of select="DefaultText" />
                                <xsl:text>&#10;</xsl:text>
                                <xsl:value-of select="FemaleText" />
                                <xsl:text>&#10;</xsl:text>
                        </xsl:for-each>
                </xsl:result-document>
                </xsl:for-each>
        </xsl:template>
</xsl:stylesheet>
```

Der Dateiname für -s muss nur eine gültige xml Datei sein, sonst nölt saxon rum

``` bash
 java -jar ~/Downloads/saxon/saxon9he.jar -s:./data/localized/de_patch/language.xml -xsl:/home/xar/gitrepos/poe_translation/translation_helper/stringextract.xsl -threads:4
```

# Strippen aller Texmesh Tags
Vorher müssen die Pfade auf dein System angepasst werden. In Cleanup.java Zeile 45, 48, 51. Wenn die Ausgabeordner nicht existieren werden sie erzeugt.

Hinweis: Die Cleanup.java darf für javac keine Byte Order Mark haben, sonst rafft der Prozess das nicht.

Java 8:
``` bash
<git repo>\translation_helper\PoE2 - eclipse project text normalisierer\src>"c:\Program Files (x86)\Java\jdk1.8.0_161\bin\javac.exe" -encoding utf8 .\base\Cleanup.java .\base\StringtableFile.java .\base\package-info.java
```
oder Java 9/10:
``` bash
<git repo>\translation_helper\PoE2 - eclipse project text normalisierer\src>"c:\Program Files\Java\jdk-10.0.2\bin\javac.exe" -encoding utf8 -cp "../lib.*" .\base\Cleanup.java .\base\StringtableFile.java .\base\package-info.java --add-modules java.xml.bind
```
``` bash
<git repo>\translation_helper\PoE2 - eclipse project text normalisierer\src>cd ..
```
``` bash
<git repo>\translation_helper\PoE2 - eclipse project text normalisierer>java -cp "src;lib/*" base.Cleanup
```