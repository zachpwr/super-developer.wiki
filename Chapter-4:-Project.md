Now that we've explored the three foundational components of web development (HTML, CSS, and Javascript), let's put it all together and create a website! For this chapter, please make sure that you have the required software and accounts (see README.md).

# Step 0 - Setting Up
First, we'll need to create a directory (folder) for our webpage. Somewhere on your computer, create a directory called `my-website`. This is where we will put our HTML file and our website files.

![Screenshot](https://github.com/zachpwr/super-developer/blob/master/wiki/step0.png)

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

This is what our webpage will look like at this point:

![Preview](https://github.com/zachpwr/super-developer/blob/master/wiki/step3.png)

# Step 4 - Adding Links

Now that we have some information about ourselves, we want to allow our users to visit our social media accounts. To do this, we can add links to these pages.

Before we add these links, let's create a section to put them in. Recall that `<div>` tags can be used to organize information into invisible boxes. Therefore, we should add a `<div>` to house our links.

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
        <div class='my-links'></div>
    </body>
</html>
~~~~

_Please note that I've added the class 'my-links' to this tag._

Now that we have this section, let's give it a title. Just like we did in the 'About Me' section, we can use the `<h2>` tag to title our section.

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
        <div class='my-links'>
            <h2>My Links</h2>
        </div>
    </body>
</html>
~~~~

It's time to add some links. In HTML, links can be created using the `<a>` tag. The text for the link can be placed inside of the opening and closing `</a>` tag. Let's create a link to the Binghamton University homepage.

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
        <div class='my-links'>
            <h2>My Links</h2>
            <a>Binghamton University</a>
        </div>
    </body>
</html>
~~~~

Cool! Now, we have to tell the computer where to go when the link is clicked. To do this, we will add an _attribute_ to the `<a>` tag. The attribute we will use is called `href`. We can set the `href` equal to the URL of the website we want to navigate to. Check out the code below:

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
        <div class='my-links'>
            <h2>My Links</h2>
            <a href='http://www.binghamton.edu'>Binghamton University</a>
        </div>
    </body>
</html>
~~~~

Now we have a working link to Binghamton's website. Feel free to add more of these to your webpage (ex. Facebook, GitHub, Twitter, etc.)

This is what our webpage will look like now:

![Preview](https://github.com/zachpwr/super-developer/blob/master/wiki/step4.png)

# Step 5 - Adding Style

Our website is looking a little boring. Let's add some colors and fonts! To do this, we'll need to use _Cascading Style Sheets_ or _CSS_.

CSS has a pretty simple syntax. In order to apply a style, you can use `key: value;` pairs. The key represents the property you are trying to set, and the value is the modifier for that property. For example, if we wanted to set the background color to blue, the key would be `background-color` and the value would be `blue`. This would give us a key-value pair of `background-color: blue;`. 

Notice that we use a colon to separate the key and the value, and that we end the pair with a semicolon. This is part of the syntax.

Let's start adding some styles. To do this, we first need to add a `<style>` tag to our HTML. This tag can go anywhere within our head/body tags. Let's add the style tag:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
        <style type='text/css'>

        </style>
    </head>
    <body>
        <img src='profile_pic.png'/>
        <h1>Glenn G. Bartle</h1>
        <div class='about-me'>
            <h2>About Me</h2>
            <p>Blah blah blah blah blah</p>
        </div>
        <div class='my-links'>
            <h2>My Links</h2>
            <a href='http://www.binghamton.edu'>Binghamton University</a>
        </div>
    </body>
</html>
~~~~

Now, using the CSS chapter of this wiki, we can start adding styles to the elements of our page.

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>Glenn G. Bartle</title>
        <style type='text/css'>
            body {
              background-color: #31343f;
              font-family: 'Dosis', sans-serif;
              text-align: center;
              padding: 100px;
            }
    
            h1 {
              font-size: 50px;
              color: #dedbde;
            }

            h2 {
              font-size: 30px;
              margin-bottom: 20px;
            }

            .profile-pic {
              width: 150px;
              height: 150px;
              border-radius: 75px;
              border: 5px solid #dedbde;
            }

            .about-me {
              background-color: #353b45;
              padding: 100px;
              color: #c4c2c4;
            }

            .about-me p {
              text-align: left;
            }

            .my-links {
              background-color: #49515e;
              padding: 100px;
              color: #c4c2c4;
            }

            .my-links a {
              color: #c4c2c4;
              background-color: #31343f;
              border-radius: 5px;
              padding: 10px;
              margin: 20px;
              text-decoration: none;
            }

            .my-links a:hover {
              background-color: #c4c2c4;
              color: #31343f;
            }
        </style>
    </head>
    <body>
        <img src='profile_pic.png'/>
        <h1>Glenn G. Bartle</h1>
        <div class='about-me'>
            <h2>About Me</h2>
            <p>Blah blah blah blah blah</p>
        </div>
        <div class='my-links'>
            <h2>My Links</h2>
            <a href='http://www.binghamton.edu'>Binghamton University</a>
        </div>
    </body>
</html>
~~~~

One thing you may be wondering from this code is 'How is `#dedbde` a color?'. This is a method of representing a color using hexadecimal. The actual way that this works is beyond the scope of this workshop. However, it is a concise way of representing colors.

Now, our website is looking pretty cool! However, we are using the font 'Dosis' which is not widely available. To make sure that our webpage can use this font, we can use Google Fonts (a web font service) to serve this font to the user's browser. Add this line before your CSS:

~~~~html
<link href="https://fonts.googleapis.com/css?family=Dosis" rel="stylesheet">
~~~~

Now, our user will see the font 'Dosis'.

Feel free to play around with fonts, colors, and layouts. There are tons of CSS properties that can be used to style your website, so do some research and make your website look great!

# Step 6 - Hosting

Now that we have a website, we want to make it visible to the world. We can do this _for free_ using GitHub Pages. This service allows us to make our website publicly available. To do this, head over to your GitHub dashboard and create a public repository with the name `<username>.github.io`. Replace `<username>` with your exact GitHub username.