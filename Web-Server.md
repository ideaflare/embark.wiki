// TODO write this wiki page.. contributions welcome!

##Hosting the server over WCF requires access rights to chat over the interwebs

Either:
- run it in admin mode 
- or allow your server app to use the your-machine:port/embark/ uri
  - netsh http add urlacl url=http://+:8080/embark user=\Everyone
  - netsh http delete urlacl url=http://+:8080/embark

For more detail, see [this StackOverflow answer](http://stackoverflow.com/questions/8727293/http-could-not-register-url-http-8000-hellowcf-your-process-does-not-have/17242260#17242260)

## OWIN/Katana

Embark opts for WCF HTTP server hosting as opposed to OWIN/Katana simply to avoid external dependencies.
The trade-off is simply so that Embark can be a single .dll < 50kb and have a very small and understandable code base. 