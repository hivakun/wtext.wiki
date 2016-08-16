==== Creating Links ====
The library provides the <code>Links</code> factory class for the users easily create different types of links. Every single type can be renamed with an alias.
There are different methods for each type.

{| border="0" cellspacing="0" cellpadding="2"
|+ Sections
! WText Code
! Mediawiki Markup
|-
||Sections.newSection("Section")||<nowiki>== Section ==</nowiki>
|-
|-
||Sections.newSubsection("Subsection")||<nowiki>=== Subsection ===</nowiki>
|-
|-
||Sections.newSubSubsection("Sub-subsection")||<nowiki>==== Sub-subsection ====</nowiki>
|-
|}

The link itself is a text element. So, the user can easily format it as desired.

Example:

<source lang="java">
Link myLink = Links.newExternalLink("https://github.com/hivakun/wtext");
myLink.format(TextFormat.ITALIC);
</source>