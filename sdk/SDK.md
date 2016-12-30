PureBASIC SDK
=============

PureBASIC ships with its own SDK (Software Development Kit), located in the `/sdk/` folder, inside PureBASIC’s setup folder. The contents of the SDK will vary according to the host OS.

------------------------------------------------------------------------

<!-- #toc -->
-   [PureBASIC SDK Directory Tree](#purebasic-sdk-directory-tree)
    -   [PB 5.51 for Windows:](#pb-551-for-windows)
    -   [PureBASIC 5.51 for Linux:](#purebasic-551-for-linux)
    -   [PureBASIC 5.51 for Mac OS X:](#purebasic-551-for-mac-os-x)

<!-- /toc -->

------------------------------------------------------------------------

PureBASIC SDK Directory Tree
============================

PB 5.51 for Windows:
--------------------

    %PROGRAMFILES%\PureBasic
    |
    └───SDK
        │   CompilerInterface.txt
        │   LibraryMaker.exe
        │   Readme.txt
        │
        ├───DirectX9 Redistribuable
        │   └───x64
        │           d3dx9_42.dll
        │
        ├───DLL Importer
        │   │   DLL Importer.exe
        │   │   Readme.txt
        │   │
        │   └───PureDLL
        │           PureBasic.pbl
        │
        ├───DocMaker
        │   │   DocMaker.exe
        │   │   Readme.txt
        │   │
        │   ├───English
        │   │       Library.txt
        │   │
        │   ├───French
        │   │       Library.txt
        │   │
        │   └───German
        │           Library.txt
        │
        ├───Header Converter
        │       Header Converter.exe
        │       Header Converter.exe.manifest
        │
        ├───Interface Importer
        │       Interface Importer.exe
        │
        ├───NAsm
        │   │   Test.asm
        │   │   Test.desc
        │   │
        │   └───Gadget
        │           ComboBox.asm
        │           ComboBox.Desc
        │
        ├───PureUnit
        │       PureUnit.exe
        │       PureUnit.res
        │       PureUnitGui.exe
        │       PureUnitKeywords.txt
        │       Readme.txt
        │
        ├───Syntax Highlighting
        │       example.pb
        │       SyntaxHilighting.dll
        │       SyntaxHilighting.exp
        │       SyntaxHilighting.lib
        │
        └───VisualC
            │   PureLibraries.cmd
            │   ReadMe.txt
            │
            ├───ObjectManagement
            │       CreateTicket.c
            │       DisplayTicket.c
            │       IsTicket.c
            │       makefile
            │       Ticket.c
            │       Ticket.desc
            │       Ticket.h
            │       Ticket.pb
            │       Ticket_DEBUG.c
            │
            ├───PureLibraries
            │   │   DebuggerModule.h
            │   │   FunctionPrototypes.h
            │   │   PureLibrary.h
            │   │
            │   ├───Array
            │   │       Array.h
            │   │
            │   ├───Event
            │   │       Event.h
            │   │
            │   ├───Gadget
            │   │       Gadget.h
            │   │       GadgetCommon.h
            │   │
            │   ├───ImageDecoder
            │   │       ImageDecoder.h
            │   │
            │   ├───LinkedList
            │   │       LinkedList.h
            │   │
            │   ├───Map
            │   │       Map.h
            │   │
            │   ├───Memory
            │   │       Memory.h
            │   │
            │   ├───Object
            │   │       Object.h
            │   │
            │   ├───SoundPlugin
            │   │       SoundPlugin.h
            │   │
            │   └───SystemBase
            │           SystemBase.h
            │
            ├───SampleGadget
            │       ListIconSampleGadget.c
            │       ListIconSampleGadget.desc
            │       ListIconSampleGadget.h
            │       ListIconSampleGadget.pb
            │       makefile
            │
            ├───SampleImagePluginReal
            │       ImageDecoderFAKE.c
            │       ImageDecoderPLUGIN.h
            │       ImageEncoderFAKE.c
            │       ImageFAKE.h
            │       ImagePluginFAKE.Desc
            │       makefile
            │
            ├───SampleSoundPlugin
            │       makefile
            │       SoundPluginFAKE.c
            │       SoundPluginFAKE.Desc
            │       SoundPluginFAKE.h
            │
            └───SimpleLibrary
                    FloatReturn.c
                    makefile
                    MessageBox.c
                    Simple.c
                    Simple.desc
                    Simple.h
                    Simple_DEBUG.c
                    StringMultiply.c

PureBASIC 5.51 for Linux:
-------------------------

    purebasic
    |
    └───sdk
        │   CompilerInterface.txt
        │
        ├───c
        │   │   README
        │   │
        │   ├───examples
        │   │   ├───image
        │   │   │       BlurImage.c
        │   │   │       BlurImage.desc
        │   │   │       BlurImage.pb
        │   │   │       makefile
        │   │   │       PureLibrariesMaker.log
        │   │   │
        │   │   └───window
        │   │           MagicWindow.c
        │   │           MagicWindow.desc
        │   │           MagicWindow.pb
        │   │           makefile
        │   │           PureLibrariesMaker.log
        │   │
        │   └───PureLibraries
        │       │   PureLibrary.h
        │       │
        │       ├───Array
        │       │       Array.h
        │       │
        │       ├───Debugger
        │       │       DebuggerModule.h
        │       │
        │       ├───Event
        │       │       Event.h
        │       │
        │       ├───Gadget
        │       │       Gadget.h
        │       │       GadgetCommon.h
        │       │
        │       ├───ImageDecoder
        │       │       ImageDecoder.h
        │       │
        │       ├───LinkedList
        │       │       LinkedList.h
        │       │
        │       ├───Map
        │       │       Map.h
        │       │
        │       ├───Memory
        │       │       Memory.h
        │       │
        │       ├───Object
        │       │       Object.h
        │       │
        │       ├───SoundPlugin
        │       │       SoundPlugin.h
        │       │
        │       └───SystemBase
        │               SystemBase.h
        │
        ├───libraries-maker
        │   │   README
        │   │
        │   ├───asm
        │   │       makefile
        │   │
        │   └───c
        │           IncrementTestCounter.c
        │           makefile
        │           purebasic.exe
        │           ResetTestCounter.c
        │           TestCounter.a
        │           TestCounter.c
        │           TestCounter.desc
        │           TestCounter.h
        │           TestCounter.pb
        │           TestCounterPLUGIN.h
        │           TestCounterString.c
        │
        ├───pureunit
        │       pureunit
        │       pureunit.res
        │       pureunitkeywords.txt
        │       readme.txt
        │
        └───so-importer
                glibc.pbl
                README

PureBASIC 5.51 for Mac OS X:
----------------------------

    /PureBasic/
    |
    └───sdk
        │   CompilerInterface.txt
        │
        ├───c
        │   └───PureLibraries
        │       │   PureLibrary.h
        │       │
        │       ├───Array
        │       │       Array.h
        │       │
        │       ├───Debugger
        │       │       DebuggerModule.h
        │       │
        │       ├───Event
        │       │       Event.h
        │       │
        │       ├───Gadget
        │       │       Gadget.h
        │       │       GadgetCommon.h
        │       │
        │       ├───ImageDecoder
        │       │       ImageDecoder.h
        │       │
        │       ├───LinkedList
        │       │       LinkedList.h
        │       │
        │       ├───Map
        │       │       Map.h
        │       │
        │       ├───Memory
        │       │       Memory.h
        │       │
        │       ├───Object
        │       │       Object.h
        │       │
        │       ├───SoundPlugin
        │       │       SoundPlugin.h
        │       │
        │       └───SystemBase
        │               SystemBase.h
        │
        └───pureunit
            │   pureunit
            │   pureunit.res
            │   PureUnitKeywords.txt
            │   Readme.txt
            │
            └───PureUnit.app
                └───Contents
                    │   Info.plist
                    │
                    ├───MacOS
                    │       PureUnit
                    │
                    └───Resources
                            PureUnit.icns
