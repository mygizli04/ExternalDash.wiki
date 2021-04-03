**Short answer:** Minehut sucks.

**Long answer:**
Minehut used to have a [simple email and password login endpoint (/users/login)](https://api.bennydoesstuff.me/#/users/login). However since Minehut logins now go through Super Leauge (ever notice how the login screen is a completely different website?) that endpoint no longer works. Super League uses [auth0](https://auth0.com/) for logins instead of a custom solution which means we no can no longer use the easy-to-use, efficent, secure enough endpoint without bother. 

So we have to use a workaround. Ghost logins! Ever notice how you don't have to log in again once you log in once? When you visit minehut once, and then visit it again, you are not redirected to super league and back (that would be even more slower and painful). You probably know that cookies are responsible for this. But if you ever used a cookie editing extension you will see any sane website will never just store your username and password in a cookie. Instead they store (in this case multiple) token(s) so our browser can just send the token back to minehut, so we don't need to authenticate again!

I could ask people for their cookies but afaik that'd require an extension on peoples browsers and getting a HAR file is already built into chrome which is easy to parse in node since it is just a JSON file which javascript has native support for.

A HAR file is a representation of the files transmitted back and forth to the minehut server and you. When we save all the requests as HAR, it also records all the necessary keys we need in order to login to minehut. We could just keep re-using the same tokens but in order to extend their lifespan we can request _another_ token with the token we already have! The newly requested tokens are recorded into minehut.json every time you activate the tool, and you must also not share both minehut.har and minehut.json with *anybody* or else they can log into your account.

[Minehut's take](https://github.com/Minehut/Meta/issues/55) about actually supporting this use seems to be "idk we haven't talked about it" 