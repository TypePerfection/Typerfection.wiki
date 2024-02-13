Next.js handles the routing for our page. This has 3 parts: Middle ware, compiling, and serving. 

## Middleware / Authentication
Middleware is a program we can run in between a request and an output from the web server. It can be used for several things, but the main use is authentication.

For instance, if a user going to a profile page and give the server a profile ID of 42, the server can run a piece of code to verify that our user is allowed to go there. This effectively give us gates on our site. Middle ware is like the gate and we can tell it to only open under certain circumstances.

To verify a user, after we login, our authenticator will give the client a special cookie called a "session token". This token is a cryptographic key. The server can ask for the clients token whenever we need it, so data and pages can be allowed on the fly without reentering passwords. (A good authenticator will also check other values, like ip address, instead of just session token. The token is, at the end of the day a file, and if someone steals that file, they can log on with all of that file's user's permissions.)

## Compiling

When you run NPM run dev, Tailwind CSS and Typescript are compiled as well as Next.js's dependencies to create our page. This is initialized by package.json. The code for those apps is stored in the node_modules folder. ```npm install``` is how you can grab the most recent version of dependency libs. The server also still runs in the background, and will handle things like prisma requests.

## Serving

Once the code has been compiled, Next.Js will prerender parts of the page for the client. This is called server rendering, and is used for things like database queries. We do not want the clients to have the code to access our database, because if we give them the code to do that, a bad actor could query or create or delete anything they wanted. We could just run permissions on those requests, but we might not want a user modifying data they 'own' without vetting their request first. A user should not be able to change their username to one held by another user, for instance. Other things, like ID, should never be modified or deleted, but can be read.