The design of the various pages is documented within data/pages directory. 

What isn't documented there is that when WebKit fails to show a URI or a MIMEtype, Oddysseus hands it off to another application. Unique to Oddysseus it will even try and get other applications to stream content off the Web, before falling back to downloading it before opening it.