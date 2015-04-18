Welcome to the Embark wiki!

Embark is about starting a new adventure, a clean slate. It's intended to help you to defer the plumbing or commitment of choosing a specific database technology.

DB agnostic architecture keeps data storage a tool, instead of a constraint. The idea is that you use something quick and practical to persist data, preferably behind some abstraction layer like a repository or data provider. When the time comes that you confirm that yes, you are going to scale beyond Facebook and need a big-data DB or that you need a DB supported by a big company before you go live - then the switch to that DB should only take 2-3 days (I've done this, so has Uncle Bob[](https://www.google.co.za/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CBwQtwIwAA&url=http%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DasLUTiJJqdE&ei=qUYyVbKYKuvd7QbazIGQAg&usg=AFQjCNFmuTWrAhh3OseXs5lznsKrOMnHOw&sig2=b1i_pnK7e4z2d9Bg6LwpLw&bvm=bv.91071109,d.bGQ)).

You should be able to do any queries, with a little creativity - and not worrying too much about GetAll() operations, unless they start to take seconds instead of milliseconds.

If there is anything lacking about Embark to make it usable and fast enough while prototyping - please tweet @ubrgw or email embarkDB@gmail.com with any thoughts, or better yet, pull requests ;)