# SORRY: CANCELLED. will be removed soon.

 
> This is a work in progress project to make a AndStatus manual: our community can add to it.

# AndStatus User Manual Project

## Instructions:

To edit this page you need to sign up with Github first. Then go to https://github.com/andstatus/andstatus and click star to add the repository to follow (AndStatus) changes each time you sign in to Github. Now you can start filling up this User Manual.

## A. Creating the [table of contents](#toc). 
So we need to structure the manual with topics like signing up a new account, working with the interface and we need to cover all the settings and features of AndStatus. If you want to add topics to the manual you can do so by simply adding items to the table of contents. Someone else or you yourself in a later stage will fill up that item.

## B. Fill up those [topics](#topics).
You can start by deciding what part of AndStatus you want to tackle. If its a new topic/issue/menu-item/bug/question; add it to the table of contents and think of tags that fit your entry. Use AndStatus descriptors to "tag", use at least 2 tags. Use 3 asterisks(*) to separate your entry from the others. Use pictures or whatever to make it as user friendly and clear as possible. End a line with two or more spaces!

_example:_
```
  * * *
  _How do I change the colors in AndStatus_    
  three dots icon > settings > Appearance > Color Theme to change     
  tags: settings,colors,appearance,changing colors,look    
 
  * * *
```
_result:_ 

  * * *
  _How do I change the colors in AndStatus_    
  three dots icon > settings > Appearance > Color Theme to change     
  tags: settings,colors,appearance,changing colors,look    
  * * *

* * *

## Frequently Asked Questions:
- I want to help but I'm not bothering with github.
> Send your contribution to bulletbites@gmail.com. I'll put it on github. 

- Why the hell would you even make this? The wiki is useless for making a functional manual?
> ![Andstatus search](http://i.imgur.com/qr4oV9I.png)
> The search feature of Github is a real powerhouse and using tags, good descriptors, etc. will make this manual useful.
> In time the manual will be optimized and probably a pdf document btw.

- I have trouble with the Github Markdown? Any tools?
> Here are some useful tools to tackle Githubs code:  
> from word to html: http://wordtohtml.net/  
> from html to GitHub Flavored Markdown: http://domchristie.github.io/to-markdown/  
> general info: https://guides.github.com/features/mastering-markdown/   

- How do you add images to the manual?
> Use http://imgur.com/ then add the image url that way  
> `example url that works looks like this: http://i.imgur.com/qr4oV9I.png`

- How do you make links (anchors) within the page?
>`Click [here](#anchorexample) and <a name="anchorexample">target of the anchor</a>`

* * *



# <a name="toc">Table of contents</a> 
>End a line with two or more spaces!
>In time all the toc will have anchors

1. Getting started  
2. AndStatus basics  
3. Sending and replying  
4. Attached images: sending and showing  
5. Direct (private) messages  
6. Mentions  
7. Search (local search)  
8. Global search
9. Settings  
9.1 Accounts  
9.2 Appearance    
-9.2.1 Application language  
-9.2.2 Color Theme  
-9.2.3 Action bar background color  
-9.2.4 Action bar text and icon color  
-9.2.5 Background color for the Dark/Light theme  
-9.2.6 Size  
-9.2.7 Rounded avatars  

* * * 

# <a name="topics">Topics</a>



# Introduction

AndStatus is an Open Source low traffic social networking client with tree-like threaded conversations. It supports multiple protocols, including GNU social, Twitter and Pump.io. AndStatus combines your accounts from all networks into one Timeline and allows you reading and posting even while you are offline.

Link to this guide is available in the Action bar->Help.

Change Log on the next page will allow you to see descriptions and links to discussions of all features of AndStatus.

# 1\. Getting started

Tap "Get Started" button below: screen to add new account will be opened.

First you will be prompted to select a Social network of an account from a list. Twitter, Pump.io and several "GNU social"-type systems (Quitter, LoadAverage and Vinilox) are preconfigured.

In a case your ("GNU social"-type) system is not listed, tap "Discover open instances" menu item to choose a system from a live online list, maintained by GNU social community; or "Add new system" manually before adding new account.

For Twitter you are allowed to press "Add this account" immediately. For other systems you will be prompted to type your Username and Password before you will be allowed to "Add this account".

After successful creation of an account, please tap "left arrow" on an "Action bar" or "Back" button on your device. This time a Home Timeline will be opened, and messages for this account will start downloading from the Internet.

Congratulations! Please read below about what you can do further.

And don't forget to add AndStatus's widget to a Home screen of Your device: the widget will inform you about new messages and may be used to launch AndStatus.

# 2\. AndStatus basics

The first view of AndStatus (after at least one account has been added) contains a Home Timeline.

In order to perform an action on a message in the list you should **hold down** on it to get its "Context menu".

You may **click** a message to get more details on it and to see a conversation tree to which the message belongs.

Open a "Navigation Drawer" on a left and tap current Timeline type item ("Home") to switch to the other views.

# 3\. Sending and replying

1\. In order to update your status, tap the "Post" button ("Tweet" for Twitter). It looks like an "Envelope+". Message editor will be opened at a bottom of the screen.

2\. Type in a text of your message into the text area.

3\. Optionally, attach an image to your post. Now, as a message Editor is visible, another button appears on an Action bar: "Paperclip+". (The "Attach" menu item may be hidden under an "Overflow" button: "three vertical dots"). Tap on that "Attach" button and select a picture. After successful attachment of the image you will see "(with media)" text above a text area, where your are composing your message.

4\. Tap **Send** to send your message. If you are offline, the message will be put into a Queue to be automatically sent later. (Use "Commands in a queue" menu item to see your unsent messages in the Queue)

In order to reply, **hold down** a message and select **Reply** from a Context menu, type in your reply at the bottom.

To abort a post or reply, simply tap the "Hide" button to hide the text area.

# 4\. Attached images: sending and showing

## 4.1\. Sending images

First way to attach a picture to a post is described in a previous section: you can attach an image to a message, while creating the message.

Another way to send an image is to "Share" it via AndStatus: here you start from an image in another application. E.g. you want to take a photo and send it to a social network. Do this:

1\. Take a picture / find it in a Gallery and click on the picture's thumbnail to open it.

2\. Select "Share" in the menu. Most of applications do have a "Share" action...

3\. Select "AndStatus" in a list of applications, which declared that they can share images.

4\. Now you're in AndStatus. If you have more than one account, select a desired account, otherwise you will be immediately forwarded to a Message Editor.

5\. Now you are in a Message Editor, with the picture already attached (you should see the "(with media)" text above a message text box).

6\. Type any text and tap "Send". (It's not allowed to send an image without any text)

## 4.2\. Showing attached images

We have these settings (in the Settings->Attachments):

1\. "Download and display attached images" checkbox. If it's turned off, attachments are not even downloaded thus conserving your network traffic.

Please note that when you turn this option on, images are not shown immediately, because AndStatus needs some time to download them in a background.

2\. "Attach images to my messages". When "on", you can use "Paperclip+" button ("Attach" menu item) to attach images to your message. When "off", the "Paperclip", used to attach an image to your post, is hidden.

See <a xlink:href="https://github.com/andstatus/andstatus/issues/288">here for more info</a>.

# 5\. Direct (private) messages

Open a Navigation Drawer on a left, tap current Timeline type item (Home) and select **Direct Messages** from the list.

In order to **delete** your message (public or private), **hold down** on it and select **Remove message**.

New messages are fetched to timelines in a background if you have turned on **Automatic sync** in Android "Account and Sync" settings for this AndStatus Account. In any case you may always get updates from the Internet manually using "Reload" command on an Action bar.

# 6\. Mentions

Tap current Timeline type item in a Navigation Drawer and then select **Mentions** .

Mentions will list every message that mentions your **@username** (or even mentions of all your AndStatus accounts for a "combined" timeline).

# 7\. Search (local search)

Local search searches among messages already loaded from the Internet. Hence it is available even offline.

1\. In order to find any word or phrase in a text of messages, select **Search** on an Action bar or click a dedicated **Search** button on your device.

If you wish to show messages from a specific user, please search for "username".

To see mentions of a specific User, search for "@username".

2\. To search quickly for messages by a user (an Author or a Sender of a selected message), select "Messages by UserName" from the context menu of the message. This is actually sort of a Global Search (see below).

# 8\. Global search

Global search function sends a search request directly to Social networks' servers. This is why live Internet connection to the networks is required.

First, you are presented with the results of the Local search. In parallel, AndStatus downloads results from a Social network of the selected Account (or from all Social networks, if a Timeline is "combined"). Search results are being updated upon receiving responses from the servers. In a case of connection error (i.e. no response from a server of a Social network) you will see results of a Local Search only.

Please note that pump.io system doesn't support Global search yet.

1\. Global search by a word or a phrase is initiated using its "Global search" item on an "Action bar".

2\. Another way to search globally for messages by an Author or a Sender of the selected message is to select "Messages by UserName" from a Context menu of this message.

# 9\. Settings

## 9.1\. Accounts

## 9.2\. Appearance


three dots icon > settings > Appearance > Color Theme to change  


# 9\. Settings

## [](https://github.com/andstatus/andstatus/wiki/AndStatus-User-Manual#91-accounts)9.1\. Accounts

## [](https://github.com/andstatus/andstatus/wiki/AndStatus-User-Manual#92-appearance)9.2\. Appearance

### Application language

### Color Theme

* * *
  _How do I change the colors in AndStatus_    
  three dots icon > settings > Appearance > Color Theme to change     
  tags: settings,colors,appearance,changing colors,look    

  * * *


***