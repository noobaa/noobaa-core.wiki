## download and install the iozone

login to noobaa server and run: 
- wget http://ftp.tu-chemnitz.de/pub/linux/dag/redhat/el7/en/x86_64/rpmforge/RPMS/iozone-3.424-2.el7.rf.x86_64.rpm
- rpm -ivh iozone-3.424-2.el7.rf.x86_64.rpm


The test-type is a numeric value. The following are the various available test types and its numeric value.

    0=write/rewrite
    1=read/re-read
    2=random-read/write
    3=Read-backwards
    4=Re-write-record
    5=stride-read
    6=fwrite/re-fwrite
    7=fread/Re-fread,
    8=random mix
    9=pwrite/Re-pwrite
    10=pread/Re-pread
    11=pwritev/Re-pwritev
    12=preadv/Re-preadv


* [more info](http://www.thegeekstuff.com/2011/05/iozone-examples)