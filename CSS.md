# Styling

Now that we have told the computer _which_ information we want to display, we now want to tell the computer _how_ to display it. This next step might include changing the colors, fonts, positions, and sizes of information.

In order to do this, we will need some kind of language to describe styles. However, we cannot use HTML to do this because HTML is meant to organize information. Another language, called __Cascading Style Sheets__ (CSS for short) can be used to style the information described in HTML.

## How CSS Works

CSS uses a simple syntax to list the style attributes of a particular HTML element. There are two parts needed to tell the computer how to style your information.

First, you will want to tell the computer _which_ information you will be styling. To tell the computer which element to style, you will use what is known as a __selector__. As the name suggests, the selector "selects" certain information in your HTML and styles it.

Let's style the HTML paragraph that we created in the previous section. Recall that we used a `<p>` tag to tell the computer that our text was a paragraph. Similarly, we will use `p` as our selector in CSS. This tells CSS that we want to apply a style to all `p` tags in the HTML.

But wait! We still need to tell the computer _how_ we would like to style the information. In order to visualize this, let's take a look at the code example below:

~~~~
p {
    color: blue;
    font-size: 12px;
}
~~~~

As you can see, the __selector__ is followed by a pair of curly braces (`{` and `}`). This is telling the computer that all of the styling defined in between the curly braces should be applied to the selector.

In this example, we are telling the computer to make all paragraph text blue and 12 pixels tall. Please note that each of these style attributes is on its own line, and each line is ended with a semicolon. Additionally, notice that each attribute (`color` and `font-size`) are followed by a colon, and then followed by a value. This will be the case for every attribute that you add in CSS. For example, if you wanted to also make the text in the paragraph _italic_, you would add `font-style: italic;`

## Classes and IDs

What if you want to apply a style to only one paragraph rather than all paragraphs on your webpage? This is where __classes__ and __IDs__ come in. Rather than using the _tag name_ as a selector, you can give an HTML element a specific name. In order to do this, you can use the `class` or `id` HTML attribute. Check out the below example:

~~~~
<p class="about-me">
    ...
</p>
~~~~

As you can see, we added something to the opening paragraph tag in our HTML. By adding the `class` attribute, we are telling the computer that this specific paragraph has a special name (called `about-me`). To select this special name in CSS, we can do the following:

~~~~
.about-me {
    ...
}
~~~~

Notice that there is a `.` in front of the class name. This is telling the computer that you are trying to select an HTML element based on a class. If you would like to use an ID, you would select the element using a `#`.

HTML:
~~~~
<p id="about-me">
    ...
</p>
~~~~

CSS:
~~~~
#about-me {
    ...
}
~~~~

### What's the difference between Class and ID?

The answer is simple:

__IDs__ are used when you will _only_ be selecting an individual element.

__Classes__ are used when you will be selecting an entire _class_ of elements.