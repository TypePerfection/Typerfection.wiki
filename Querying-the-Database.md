To increase efficiency on the page we can run functions in parallel. Javascript runs a single thread for most functions, but we can assign a function to run in the background. These functions are called Async functions. Async functions deal with JS's Promise API. Promises have 3 main states, waiting, success and fail.

Async functions run some code, with Promise we run Database calls, and when a return is made, we can run some code with that return value. Our code will use Next.js GetServerSideProps. This tells the server to get the return value of the function before prerendering the page for the client.

The Code will be structured as such

```
export const getStaticProps: GetStaticProps = async () => {

//Below is the query with prisma
//We tell it to await a response from the primsa class
//We need to import the prisma client for this to work. That will be in the header

const data = await prisma.post.findmany({
   //Prisma query
   });
Return {
   Props: { feed } //props is a server rendering class. This sets the props.feed to feed.
   revalidate: { 10 } //from the query only grab 10
}

```
We need to tell the page that it has props and what types they are
feed is the name, PostProps[] is the type.
(Name: type is typescript)
```
type Props = {
   feed: PostProps[]
}
```