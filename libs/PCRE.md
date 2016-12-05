    PureBASIC 5.50
    PCRE version: 8.30 (2012-02-04)

PCRE — Perl-Compatible Regular Expressions
==========================================

External Links
==============

-   [PCRE – PureBASIC Documentation](http://www.purebasic.com/documentation/regularexpression/index.html) | [License](http://www.purebasic.com/documentation/mainguide/pcre.html)

-   [PCRE.org](http://www.pcre.org/) | [Documentation](http://www.pcre.org/original/doc/html/) | [License](http://www.pcre.org/licence.txt)

-   [PCRE – WikiPedia](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions)

Code Hack: Get PCRE Version
===========================

This code displays which version of the PCRE library is used by the current PureBASIC release:

``` purebasic
; PureBASIC 5.50 --  Code provided by Fred (Oct 05, 2016): 
; http://www.purebasic.fr/english/viewtopic.php?f=13&t=66707

ImportC ""
  pb_pcre_version(void);
EndImport

regex = CreateRegularExpression(#PB_Any, "")
pcre_version = pb_pcre_version(0)
Debug PeekS(pcre_version, -1, #PB_Ascii)
```
