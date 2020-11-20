Welcome to the SimuPL-QL wiki!

[Here is that Stack_Overflow Question](https://stackoverflow.com/questions/286091/is-there-a-good-alternative-to-sqlplus-for-oracle)

Here we are building an alternative of SQL-PLUS for educational purposes only

In order to reverse engineer the executable (Have the following tools installed)
* [Ghidra](https://ghidra-sre.org/ghidra_9.2_PUBLIC_20201113.zip) on Windows
* radare2 on Linux

radare2 has a steep learning curve although I am now appreciating its usefulness. Please have Wine installed on the host.A particular example would be the graph view 
Ghidra throws an Error
`10000 nodes are the limit`
`the Program has more`
Solved by recompiling Ghidra.

If on Windows Ghidra automatically decompiles the file into x86 assembly language functions. The C code can be obtained by clicking on the function header.
Ghidra will report these libraries as missing
* KERNEL32.DLL
* MSVCR.DLL
* OCI.DLL
* USER32.DLL
Ghidra will try to rebuild the symbol tree using the inbuilt function directory.

An additional log is pushed

* PDB Universal> Missing 'PDB File' program property, unable to locate PDB
* PDB Universal> Skipping PDB processing
* Windows x86 PE RTTI Analyzer> Couldn't find RTTI type info structure.

if you don't have SQL_PLUS on your machine, A copy of the decompiled result has been posted in the repo(Feel free to play around)

Note:
Your SQL_PLUS might not work since Ghidra might mess with the Ports

SQL_PLUS might display 
ORA-12560: TNS:protocol adapter error

An easy fix for this is startup all services associated with Oracle Databases. Run the following commands

* net start OracleOraDB18Home2MTSRecoveryService 
* net start  OracleOraDB18Home2TNSListener
* net start  OracleRemExecServiceV2
* net start  OracleServiceXE

The first two services names depend on the no on installs on the machine. Might be slightly different