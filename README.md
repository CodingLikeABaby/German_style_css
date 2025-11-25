# German_style_css
We are used to coding in English. This has helped me learn the language better. So I wondered if writing in another language would have the same effect.


## Quick overview

Here is some code that uses key value tables to translate certain German CSS keywords into English before using them on the page. 
This allows us to write the main part of our CSS code in German and have it executed correctly by the browser. 



## Quick example

Normal version (English)
```css
item {
  background-color: blue;
  text-align: center;
  color: white;
}
```

Modified version (German)
```css
item {
  Hinterfrundfarbe: blau;
  Textausrichtung: Zentrum;
  Farbe: weiss;  /* Because we cannot use "ß" in this version */
}
```

## Can we use other languages ?

Of course, we can use any language with a little translation. We just need to modify the tables with our new words.


## Limitations ?

For technical reasons, we cannot use characters such as “ö,” “ä,” or “ß,” so I simplified certain words such as “Schriftgröße,” which becomes “Schriftgrosse.” 


## My example

I used this “language” to code a simple web page that displays it with an image that you can find in the /assets folder.
