# How to ask for computer help

## TL;DR

Wait... what is `TL;DR`? 

`TL;DR` is "internet" short hand for "Too Long; Didn't Read" and is used to give a very quick summary of what could be a very long document.

## OK, so here's the TL;DR

When asking for computer help, please do the following:

***
* **HELP US HELP YOU**
* Please send all requests to `Newborn_FNNDSCdev-dl <Newborn_FNNDSCdev-dl@childrens.harvard.edu>` and _NOT_ direct emails to  folks on the Advanced Computing Group team. You can also use the slack #help channel (this is actually preferred).
* Use text (please no screenshots unless *absolutely necessary*)
* Use your words. Please describe as explicitly as possible what you did.
* The following facts, ideally, would be great:
    * Your username
    * The computer on which you tried the command
    * The OS of your computer
    * The computer you tried to access
    * The command you typed
    * The response received
***

## Here's the non TL;DR :-)

### We get it

You just want to get your work done and now something _computer_ related isn't working. Uggghhh... It's soooo frustrating. Even worse, it's something Linux related and though you consider yourself half-way capable on Windows (or even MacOS) you really have no freaking clue on Linux. Usually when something "breaks" it looks like arcane hacker stuff all over the screen. Or you simply have no idea.

### We are here to help

The `dev` group is here to help with this and more. Since, however, we are all busy -- and "IT" support isn't our main job, helping us help you really goes a long way. Of course, anything FNNDSC computer related does come to us. The hospital IT will not support any FNNDSC computers since they are setup to run specialized research software.

### OK, and you don't want us to send emails to `dev` folks directly?

Preferably not. The reason for that is sending to the whole team means (hopefully) that someone from a larger pool of folks can see and get to your issue. Also, we can best track issues if sent to the `dev` mailing list. If we note a consistent issue affecting multiple people, we can best see this when the main list is emailed. If you keep sending emails to one person that information might be lost.

### What's this "Help us help you" thing?

Well, if something goes wrong with some program, frustrating as it is, an email like

#### Warning, this an example of a bad email:

```
Greetings 1337ers! 

I tried to run MatLAB and it didn't work. Please help! 

Peaz out

```

Other than the amusing slang, this message only conveys that `MatLAB` didn't work. It offers little of anything that anyone can help with. We have to come back to and ask all sorts of questions to get more info, and none of us feel like doing that dance, so the message probably lingers for a while too before being answered.

#### Here is a better email help request:

```
Dear dev -

(* Your username *)
(* The computer on which you tried the command *)
(* The OS of your computer *)
(* The command you typed *)
(* The response you got *)

My username is `rudolphpienaar` and I tried to run `MatLAB` on my FNNDSC 
computer called `pangea` running Ubuntu.

This is what I typed:

$>Matlab

This is what happened:

[rudolph@pangea:x86_64-Linux]~$>Matlab
Matlab: command not found
[rudolph@pangea:x86_64-Linux]~$>

Can you help with this?
```

This email gives us enough information to completely replicate your failure. We know your `username`, we know what computer `pangea` you used, and there is copy/paste from the terminal showing the command you typed and also the response from the terminal. We can work with this and get it fixed quickly.


### Connections matter!

Remember that we are not behind your computer screen. We can only read your words describing the situation. Here's another email example that is less than fully useful:

#### Why words are important

```
Dear dev --

My name is Elliot Easton and I tried to connect to the computer called 
titan and get a invalid credential error. Please help.
```

Ok, this is a better email, but missing some key components. Most importantly *how did you try and connect*? _Was it in a terminal? Was it via a web browser?_ Unless you tell us, we have no way of knowing.

#### Ok, Elliot, here's a better request

```
Dear dev --

Perhaps you know me as the lead guitarist of the hit group "The Cars"? Yes, Elliot Easton here.

(* Your username *)
My FNNDSC login user is `elliot.easton`.

(* The computer on which you tried the command *)
Anyway, I'm on my home computer and I've VPN'd into the BCH network.

(* The OS of your computer *)
My home computer runs Ubuntu Linux.

(* The computer you tried to access *)
I tried to access the Chris service on chris-tmp.tch.harvard.edu

(* The command you typed *)
I typed "chris-tmp.tch.harvard.edu" into my chrome browser

(* The response you got *)
In the browser window I got a error that read:

"Cannot connect to service. Remote server responded with service down"

Thanks!

PS: Support me on spotify!
```


### OK -- what's the deal with screenshots?

Your gut instinct might be to take a screenshot of what is on your computer screen. Weirdly this is actually less useful in many situations, especially when the issue is something to do with a command you typed in the terminal.

Why?

#### Pictures look pretty but we have to type out whatever text the picture contains

For a start, if you take a pic the actual "text" in that pic can't be copy/pasted by us. We have to manually type in what you typed while looking at your pretty-but-not-that-useful screenshot. It is so much quicker and easier to just click on text in the email you send and copy paste that ourselves.

#### Pictures only work with an email client that shows pictures

Sometimes a `dev` person might be reading email on a text-only email client. Or the email client might not show pictures for security reasons and the `dev` person needs to download and then open the picture. All for the sake of seeing a picture when a simply copy/paste would have worked.

#### You guys are lazy, right?

Yep. Guilty.

#### Pictures cannot be searched

If you put the error text in an email body then future references to that same error can be searched and consulted. Pictures can't be searched.

### Sometimes, though, a screenshot is good

Having said all this, if your help issue has nothing to do with something in a terminal (90% of our requests are terminal related), then by all means if a screenshot would help, please send it!

## You made it!

You got to the bottom of this document despite the TL;DR! Well done! Here's a reward for you!

https://www.binarytides.com/linux-fun-commands/

_-30-_

