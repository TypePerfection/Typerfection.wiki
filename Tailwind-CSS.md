Tailwind CSS is a CSS library of premade templates for our project. 

## Differences with stock HTML

A typical html/css file might look like this

HTML
```
<div class="profile">
   <img class="profilePicture"></img>
   //data...
</div>
```
CSS
```
.profile {
   Display:flex
   Justify: center
   Text: White
}
.profilePicture {
   Display: fixed
   Height: 20
   Width: 20
}
```

Whereas an HTML file with tailwind CSS would look like this
```
<div class="flex justify-center text-white">
   <img class="fixed h-20 w-20"></img>
   //data...
</div>
```

## Behind the Scenes

All tailwind does is take a library of css classes, like what profile and profilePicture are in the css file above, and renames them to "flex" or "justify-center". When you run ```npm run dev``` Tailwind looks to see which of its classes you are using and adds them to the css file you send to the client.
