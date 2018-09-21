Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
command name- ntfs-3g.secaudit

command description-   displays the ownership and permissions  of  a  set  of
       files  on  an NTFS file system, and checks their consistency. It can be
       started in terminal mode only (no graphical user  interface  is  avail‐
       able.)

       When  a volume is required, it has to be unmounted, and the command has
       to be issued as root. The volume can be either a block device  (i.e.  a
       disk partition) or an image file.

       When  acting on a directory or volume, the command may produce a lot of
       information. It is therefore advisable to redirect the output to a file
       or pipe it to a text editor for examination.

Explanation of output-  displays the ownership and permissions of a set of files on an NTFS file system
![](https://github.com/sanki658/Unix-and-Shell-Programming-16CS33-/blob/master/Screenshot%20from%202018-09-15%2016-59-08.png)

command name- ntfs-3g.secaudit -a

command description-  volume
              Audits  the  volume : all the global security data on volume are scanned and errors
              are displayed. If option -r is present, all files and directories are also  scanned
              and  their relations to global security data are checked. This can produce a lot of
              data.

              This option is not effective on volumes formatted for old NTFS versions  (pre  NTFS
              3.0). Such volumes have no global security data.

              When errors are signalled, it is advisable to repair the volume with an appropriate
              tool (such as chkdsk on Windows.)

Explanation of output-  displays the full auditing of security data  of a set of files on an NTFS file system
![](https://github.com/sanki658/Unix-and-Shell-Programming-16CS33-/blob/master/Screenshota%20from%202018-09-21%2012-10-09.png)


command name- ntfs-3g.secaudit -b

command description- volume [directory]
              Recursively extracts to standard output the  NTFS  ACLs  of  files  in  volume  and
              directory.

Explanation of output-  displays the  backup ACLs of a set of files on an NTFS file system
![](https://github.com/sanki658/Unix-and-Shell-Programming-16CS33-/blob/master/Screenshotb%20%20from%202018-09-21%2012-13-17.png)
