##Hosting the server over WCF requires access rights to chat over the interwebs

Either:
- run it in admin mode 
- or allow your server app to use the your-machine:port/embark/ uri
  - in the command line
    - To grant access: netsh http add urlacl url=http://+:8080/embark user=\Everyone
    - To remove access: netsh http delete urlacl url=http://+:8080/embark
  - or run [these batch files](https://trello-attachments.s3.amazonaws.com/54f89f538ec1e186a911c534/5527fc8a8a55d94cbed0ab17/a329633e001aae8b8b8deac9fcc2f98b/EmbarkDemo.zip)

For more detail, see [this StackOverflow answer](http://stackoverflow.com/questions/8727293/http-could-not-register-url-http-8000-hellowcf-your-process-does-not-have/17242260#17242260)

## OWIN/Katana

Embark opts for WCF HTTP server hosting as opposed to OWIN/Katana to avoid external dependencies.
The trade-off is simply so that Embark can be a <50kb .dll with a very small and understandable code base.