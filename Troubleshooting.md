**Q.** I updated my 1401-based project and am getting weird errors!  
**A.** Quit the browser, stop the server, and do some cleanup before starting up again.

If the server is running (`mimosa watch -s`) sometimes enough files change to cause it to crash or use old data. In more rare cases, I've updated part of the basic package configuration.

Try these commands in order of successive nuke power
~~~
mimosa clean -C
mimosa bower:clean --cache
~~~
The first command removes the entire compiled assets folder so it's rebuilt from scratch. 
The second command removes any cached bower-installed javascript packages so they're refetched from their source repos.
