# Conveying Information

The main purpose of a website is to convey information through the Internet. However, there are many different types of information that can appear on a website. For example: articles, images, links, etc.

You may be wondering how to tell the computer which information you would like to convey. In order to do this, we would need some kind of language. Luckily, all web browsers support something called __Hyper Text Markup Language__ (HTML for short).

## How HTML Works

HTML is a tag-based language. This means that we can "tag" all of the information on our page in order to help the computer differentiate between different types of data. For example, if we wanted to put an image on our page, we would use a tag named `img`. See the resemblance?

Most tags have intuitive names. For example, if you wanted to make a paragraph, you would use the tag named `p`.

### How to use tags

Here is an example: We have a paragraph of text that we would like to place on our website.

> Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas pretium, ligula laoreet porttitor dignissim, enim est ornare lacus, vel sagittis est ligula sit amet risus. Fusce dignissim eros lectus, sed ornare nunc laoreet id. Nullam vitae ornare arcu, vel interdum nunc. Donec efficitur et ante a tempor. Nunc tempor, massa at sagittis tempus, dolor odio sollicitudin felis, et vehicula erat arcu sed enim. Vestibulum nec ipsum eget risus eleifend mollis.

How do we tell the computer that this is a paragraph? Tags! Just place an __opening tag__ at the beginning of the information and a __closing tag__ at the end of the information.

~~~~html
<p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas pretium,
    ligula laoreet porttitor dignissim, enim est ornare lacus, vel sagittis est 
    ligula sit amet risus. Fusce dignissim eros lectus, sed ornare nunc laoreet id. 
    Nullam vitae ornare arcu, vel interdum nunc. Donec efficitur et ante a tempor. 
    Nunc tempor, massa at sagittis tempus, dolor odio sollicitudin felis, et 
    vehicula erat arcu sed enim. Vestibulum nec ipsum eget risus eleifend mollis.
</p>
~~~~

As you can see, we tell the computer where the start of the paragraph is by putting the `<p>` tag before our text and the `</p>` tag after our text.

## HTML Structure

When programming in HTML, you should use the standard HTML page structure.

### Doctype
Typically, this structure begins with the `doctype` tag. This tag tells the browser that you are using HTML. Here is what the tag looks like:

`<!DOCTYPE html>`

Notice that this tag is slightly odd. First, it has a `!` in front of the tag name. This will likely be the only tag that includes this symbol. Additionally, notice that the tag does not have a closing tag. Don't worry about this. The browser knows that this particular tag does not need a closing tag.

### HTML

The next tag that you should always include in your HTML document is the `html` tag. This tells the computer that all of your HTML code will be contained within this one tag. Therefore, your document should begin to look like this:

~~~~html
<!DOCTYPE html>
<html>
   ...
</html>
~~~~

Cool! Now we have a place to begin building our web page.

### Head

Inside of our new `html` tag, we need to place a tag called `head`. The `head` tag contains information about our HTML page that is not actually displayed to the user. You can think of this as a hidden bundle of information about our page. Let's add this now:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        ...
    </head>
</html>
~~~~

### Title

Typically, we will use a tag called `title` inside of our new `head` tag to tell the browser what our page is called. This tag will contain the text that is displayed in the browser tab as well as on search engines like Google. Let's name our page "My First Website":

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>My First Website</title>
        ...
    </head>
</html>
~~~~

### Body

You might be wondering where we put all of the actual page content. Well, that's what the `body` tag is for. The `body` tag literally contains the body of our page. All of the information and media that we want to display on our page will go inside of the `body` tag. Let's insert one:

~~~~html
<!DOCTYPE html>
<html>
    <head>
        <title>My First Website</title>
    </head>
    <body>
        ...
    </body>
</html>
~~~~

***

[Next Chapter: CSS](https://github.com/zachpwr/super-developer/wiki/Chapter-2:-CSS)