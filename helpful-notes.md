To grep on windows: 
powershell `dir -Recurse | Select-String -pattern "Find Me"`
with some file types excluded `dir -Recurse -exclude *tga, *x, *fx, *dds, *wav, *ogg | Select-String -pattern "106"`

Regex for non-ascii `[^\x00-\x7F]`

Tactical Speed is MOSTLY handled by the engine. Modified by other sections.<br>
Rotational speed is MOSTLY handled by command section. Modified by other sections.<br>
For all sections, the ship stats are the SUM total of attributes defined by all sections.

All text configuration files are in ANSI text format. SotS cannot understand UTF8. DO NOT convert to UTF8 file format.

All text configuration files understand `//` as a comment delimiter, but do not understand `/* */` as block comments

All CSV configuration files understand `#` as a comment delimiter. DO NOT mix `//` and `#` it will error

CSV configuration files may have issues with extra spaces. ALWAYS USE: `field,field` instead of `field, field`

**AI is DEPENDENT on extended range ships in the early game at least. If they cannot reach a destination, they just sit there. They don't know how to scout with tankers.**

In Ship sections:
Preview offset = `([+Left,-Right], [+Forward,-Back], [+Down,-Up])` <br>
NOTE: It appears forward/back requires a large amount of change to have a noticeable effect. (-1000?), and more for CR/DN than for DE

For Reference:
<br>http://www.nickersonm.com/sots/SOTS%20ANY%201.7.2%20techtree%20v1.6.png
<br>http://chariot.nickersonm.com/ANY_TechTree.html