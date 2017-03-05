1. [Why msgparser when there is POIFS anyway?](#1-why-msgparser-when-there-is-poifs-anyway)
2. [Can I modify .msg files?](#2-can-i-modify-msg-files)
3. [Why storing all attachments in memory?](#3-why-storing-all-attachments-in-memory)
4. [Can I access an attached .msg file as a byte array?](#4-can-i-access-an-attached-msg-file-as-a-byte-array)
5. [There is "room for improvement". Can I help?](#5-there-is-room-for-improvement-can-i-help)
6. [I need more information. Where to get it?](#6-i-need-more-information-where-to-get-it)
7. [What's the quality of the code?](#7-whats-the-quality-of-the-code)
8. [Which Java versions are supported?](#8-which-java-versions-are-supported)
9. [Is it possible to access compressed RTF bodies?](#9-is-it-possible-to-access-compressed-rtf-bodies)
10. [Is there any other alternative library?](#10-is-there-any-other-alternative-library)

### 1: Why msgparser when there is POIFS anyway?
Apache POI - POIFS is a library for parsing the OLE 2 Compound Document format. As such a file, an .msg file contains internally something like a filesystem with folders and documents. msgparser provides the functionality to retrieve the most important information from these directories and documents. See fileformat.info for information about the internal structure of an .msg file.

### 2: Can I modify .msg files?
Not with this library. You would have to resort to the Apache POI - POIFS library.

### 3: Why storing all attachments in memory?
It is clearly not very nice to store all attachments in memory, because they may be really big. On the other hand, it is much more convenient and we are hoping that the JVM has more memory to offer than the mailserver is willing to accept as the maximum mail size.

### 4: Can I access an attached .msg file as a byte array?
Not yet. See next question...

### 5: There is "room for improvement". Can I help?
Sure. The msgparser is open source. Thus, you can download the source code and provide ideas or even patches.

### 6: I need more information. Where to get it?
There is little information about the .msg file format in the Internet (apart from fileformat.info). If you know of any other source of information that would help to improve the code, please let us know.

### 7: What's the quality of the code?
msgparser is used in productive environments. Unfortunately, we do not have the time and resources to test a wide range of .msg files. On the other hand, it worked smoothly for those we tested and if you really need such a library, there are not many other (free, open source) choices.

### 8: Which Java versions are supported?
msgparser needs at least Java 5.

### 9: Is it possible to access compressed RTF bodies?
Yes.

### 10: Is there any other alternative library?
Apache provides with POI-HSMF also a library for reading the content of an Outlook MSG file.