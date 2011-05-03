4.7.2 build notes:

- Build 4.7.2:

In Qt directory (VS2008 cmd prompt):

    configure -release -nomake demos -nomake examples -no-qt3support -no-stl -no-exceptions -opensource -system-sqlite -openssl -I C:\OpenSSL-Win32\include

    nmake

Converting headers for include (Cygwin):

    ~/cm/src/lmk/qthcp ./include C:/Qt/4.7.2/

