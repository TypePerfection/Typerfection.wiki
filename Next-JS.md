# Next.js

Next.js handles the routing for our page. This has 3 parts: Middle ware, compiling, and serving. 

## Middle Ware / Authentication
Middle ware is a program we can run in between a request and an output from the web server.
For instance, if a user going to a profile page and give the server a profile ID of 42, the server can run a piece of code to verify that our user is allowed to go there. This effectively give us gates on our site. Middle ware is like the gate and we can tell it to only open under certain circumstances.

To verify a user, after we login, our authenticator will give the client a special cookie called a "session token". This token is a cryptographic key. The server can ask for the clients token whenever we need it, so data and pages can be allowed on the fly without reentering passwords. (A good authenticator will also check other values, like ip address, instead of just session token. The token is, at the end of the day a file, and if someone steals that file, they can log on with all of that file's user's permissions.)

## Compiling

