FAQ

What about security?

Running an executable isn't a great way to install a program. The normal Zero Install process of dragging a feed link to a trusted installation program is much better. However, distributions have been very slow to support this. 0export is an attempt to boot-strap the adoption process. The setup.sh script is designed to be easy to parse, so that in future it can be used as a simple archive. 

Why doesn't it confirm before trusting the keys?

If the setup.sh is genuine then this is what you want. If it isn't, it's already too late. Even if the normal install script asked for confirmation, a malicious version could be modified to skip the check. One of many reasons why install scripts are a bad idea. 

***
well - but not every modification is easy to do: hacking a web page may be easy, hacking a local database may be much harder to perform. If s.o. has good protection for their trust database, such extra confirmation is inconvenient but may still make more sense than not. 



