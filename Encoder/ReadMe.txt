========================================================================
    CONSOLE APPLICATION : GetMainInfo Project Overview
========================================================================

AppWizard has created this GetMainInfo application for you.

This file contains a summary of what you will find in each of the files that
make up your GetMainInfo application.


GetMainInfo.vcxproj
    This is the main project file for VC++ projects generated using an Application Wizard.
    It contains information about the version of Visual C++ that generated the file, and
    information about the platforms, configurations, and project features selected with the
    Application Wizard.

GetMainInfo.vcxproj.filters
    This is the filters file for VC++ projects generated using an Application Wizard. 
    It contains information about the association between the files in your project 
    and the filters. This association is used in the IDE to show grouping of files with
    similar extensions under a specific node (for e.g. ".cpp" files are associated with the
    "Source Files" filter).

GetMainInfo.cpp
    This is the main application source file.

/////////////////////////////////////////////////////////////////////////////
Other standard files:

StdAfx.h, StdAfx.cpp
    These files are used to build a precompiled header (PCH) file
    named GetMainInfo.pch and a precompiled types file named StdAfx.obj.

/////////////////////////////////////////////////////////////////////////////
Other notes:

AppWizard uses "TODO:" comments to indicate parts of the source code you
should add to or customize.

Main connection configuration:

The Encoder reads MainConnect.ini from its working directory and writes
Data\Local\HuyBeoConnect.msil to the export directory. The [MainInfo] section
must contain CustomerName, IpAddress, IpAddressPort, ClientVersion, and
ClientSerial. IpAddressPort must be between 1 and 65535. ClientVersion may be
entered as a dotted version such as 1.04.05 or as its five digits 10405; the
Encoder writes the dotted form expected by the Main. ClientSerial must contain
exactly 16 characters.

ClientVersion and ClientSerial must match ServerVersion and ServerSerial in
the GameServer configuration. IpAddress and IpAddressPort must point to the
ConnectServer, not the GameServer port.

/////////////////////////////////////////////////////////////////////////////
