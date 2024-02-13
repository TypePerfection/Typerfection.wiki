To increase efficiency on the page we can run functions in parallel. Javascript runs a single thread for most functions, but we can assign a function to run in the background. These functions are called Async functions. Async functions deal with JS's Promise API. Promises have 3 main states, waiting, success and fail.

## Async Functions / Promise

Async functions run some code, with Promise we run Database calls, and when a return is made, we can run some code with that return value. This is the success state. Our code will use Next.js GetServerSideProps. This tells the server to get the return value of the function before prerendering the page for the client.

We can also run some code if the promise fails, in our case that would mean the db could not be connected to. My test with posts does not have this function right now. We could tell our site to display a "server not found" message if this happens. We can also do the same in the waiting state. We could tell the site to display a spinner or icon showing that the server is processing the user's request.

## The Code

This is making a type for typescript that our async function will return. This is like a forced struct from the C languages.
Feed is the name, PostProps[] is the type.
(varName: type is how we declare vars in typescript)
```
type Props = {
   data: PostProps[] //the brackets indicate this is an array 
}
```

The async function will be as such:

```
export const getStaticProps: GetStaticProps = async () => {

   //Below is the query with prisma
   //We tell it to await a response from the primsa class
   //We need to import the prisma client for this to work. That will be in the header

   const data = await prisma.post.findmany({
      //Prisma query
      });
   Return {
      Props: { data } //props is a server rendering class. This sets the props.data to data.
      revalidate: { 10 } //Revalidate tells the page to remake the query and update the site. The int is the amount of seconds between requests. 
   }
}

```

Then we can finally tell that page to render with React.FC. This means React Function Component and it allows us to make a component with props. The syntax is 

```
//we are expecting an input of the type Props. We can access the value of our props with localProps
const functName: React.FC<props> = (localProps) => { 
   return(
      <div>
         {localProps.value}
      </div>
   )
}

```
Because we need to calculate this function, we need to declare its export after instead of making a ```export default function Name```. 

Instead we will run ```export default functName``` at the end of our file to tell Next.js to render using the HTML from functName's return.