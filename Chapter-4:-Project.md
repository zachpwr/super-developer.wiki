Now that we've explored the three foundational components of web development (HTML, CSS, and Javascript), let's put it all together and create a website! For this chapter, please make sure that you have the required software and accounts (see README.md).

# Step 0 - Setting Up
First, we'll need to create a directory (folder) for our webpage. Somewhere on your computer, create a directory called `my-website`. This is where we will put our HTML file and our website files.

Next, open up Atom. Go to _File > Add Project Folder..._ and select your new directory (`my-website`). Now, you should see your empty directory in Atom.

# Step 1 - Creating the Files

Now that we have a project folder, let's start making the files for our website. In Atom, right-click on your project folder and click _New File_. Name this file `index.html`.

By naming our HTML file `index.html`, we are telling the computer that this file houses the main page of our website. In larger websites, there can be many more HTML documents. However, we will only be making one webpage in this project, and so only one HTML document is required.

Additionally, locate your profile picture. Download it or copy it into your project directory and rename it to `profile_pic.png` or `profile_pic.jpg` (depending on the original file extension).

# Step 2 - Adding Code

Cool! Now we have all of the files we need to create a webpage. Let's start adding the basic structure of our HTML document. Open up `index.html` and add the following:

~~~~html
<!DOCTYPE html>
~~~~

Now that we've created a DTD, let's continue coding by adding the top-level tag and it's closing tag:

~~~~html
<!DOCTYPE html>
<html>

</html>
~~~~

Great! Now that we have the basic structure for our HTML document, let's start developing the head of the document (the invisible stuff). Add the following:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        
    </head>
</html>
~~~~

Let's also add a title to our page inside of the head tag. In this example, I will be creating a personal webpage for Glenn G. Bartle. Feel free to use your own name and information. Remember to put both _opening_ and _closing_ tags:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
    </head>
</html>
~~~~

Now that we've taken care of the head of our document, let's start adding content to the body (the visible stuff). To start, lets add the body tag:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
    </head>
    <body>
        
    </body>
</html>
~~~~

# Step 3 - Adding Content

The next step is will be to add content to our webpage. To start, let's add our profile picture! To do this, we will need to use an `img` tag. We will use the `src` attribute to tell the computer where our image is located. One thing to note: the `img` tag is self-terminating, meaning that you can use a short-hand syntax rather than writing both an opening and closing tag. Add the following code:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
    </head>
    <body>
        <img src='profile_pic.png'/>
    </body>
</html>
~~~~

Since this is a website about ourselves, let's also add our name to the page using a Heading 1 tag (`h1`). Add the following code:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
    </head>
    <body>
        <img src='profile_pic.png'/>
        <h1>Glenn G. Bartle</h1>
    </body>
</html>
~~~~

Let's add a little more information about ourselves. To do this, let's add a block with a Heading 2 (`h2`) reading 'About Me' and a paragraph (`p`) about us. To create a block of elements, we can use the `div` tag. This makes a generic box to group elements together.

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
    </head>
    <body>
        <img src='profile_pic.png'/>
        <h1>Glenn G. Bartle</h1>
        <div class='about-me'>
            <h2>About Me</h2>
            <p>Blah blah blah blah blah</p>
        </div>
    </body>
</html>
~~~~