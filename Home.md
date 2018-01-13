## Welcome to the Embark wiki!

### About
Embark is about starting a new adventure, a clean slate. It's intended to help you to defer the plumbing or commitment of choosing a specific database technology. DB agnostic architecture keeps data storage a tool, instead of a constraint.

The idea is that you use something quick and practical to persist data, preferably behind some abstraction layer like a repository or data provider. When the time comes that you confirm and measure which DB is the best fit for the problem, or need to use a more extensive DB in a live environment for security, scaling or other reasons, then the switch to that DB should only take 2-3 days. I've done this, so has [Uncle Bob](https://www.google.co.za/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CBwQtwIwAA&url=http%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DasLUTiJJqdE&ei=qUYyVbKYKuvd7QbazIGQAg&usg=AFQjCNFmuTWrAhh3OseXs5lznsKrOMnHOw&sig2=b1i_pnK7e4z2d9Bg6LwpLw&bvm=bv.91071109,d.bGQ).

You should be able to do any queries, with a little creativity and not worrying too much about GetAll() operations.

If there is anything lacking about Embark to make it usable and fast enough while prototyping - please tweet @ubrgw or email embarkDB@gmail.com with any thoughts, or better yet, pull requests ;)

### Contents

- [Collections](https://github.com/ubrgw/embark/wiki/Collections)
  - Storage details about the POCO, DTO or primitive values you store
- [DocumentWrappers](https://github.com/ubrgw/embark/wiki/Document-Wrappers)
  - How items are returned, and embark doesn't force convertions on your entities
- [SQL Equivalents](https://github.com/ubrgw/embark/wiki/SQL-Equivalents)
  - Example of how queries in sql could translate to embark
- [Server](https://github.com/ubrgw/embark/wiki/Web-Server)
  - Info about WCF permissions and why OWIN/Katana isn't used

![Embark logo](https://trello-attachments.s3.amazonaws.com/5522d010025c17b7646b78d5/400x400/897f79c4c9e79aeeb9c2be5ae8b59322/blueLogo.png)
