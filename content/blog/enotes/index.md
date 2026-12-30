---
date: 2026-12-27
category:
  - "Blog"
tags:
  - Active
title: My e-reader setup for reading and taking notes
share_link: https://share.note.sx/euoe7sr2#3EhZyFMvdsHjF6uvyfk8Nw
share_updated: 2026-12-30T14:07:36+01:00
---
I have a [Kobo Libra Colour](https://ereader.kobo.com/products/kobo-libra-colour) e-reader, and it is amazing for reading.
Although it comes with a note-taking app, I almost never use it because getting the notes to my computer is hard.
What I want instead is a notebook where I can drop some text I want to study and when I finish writing I want it to be available in my computer.
Earlier this year, my friend Farbod showed me [KOReader](https://koreader.rocks/) which allows me to write plugins for my e-reader device.
So I decided to give it a shot and build the notebook app that I have always wanted on this device.

Here's a demo:
![](https://www.youtube.com/watch?v=TQ5Q-RZf_WU)

In the rest of this post, I explain what I wanted from this app and how did I make it work.

***

Using e-reader for entering information is different from a phone.
For some reason typing does not feel as good. Maybe because it's too slow for my typing speed.
(I don't think there's a hardware limit here. I think someone can make a faster keyboard and it might change things?)

Instead of entering information like a phone with buttons and text, I like handwritten notes with the [stylus](https://ereader.kobo.com/products/kobo-stylus-2).
The experience is similar to pen and paper, except that I can keep them alongside my other notes in the computer.

The first problem on a small screen is limited space for sketching.
For this I need an infinite canvas similar to [Excalidraw](https://excalidraw.com/).
In the default mode of the app I have a canvas plus some buttons on the side.
![marginalia-demo-1.webp](marginalia-demo-1.webp)![marginalia-demo-2.webp](marginalia-demo-2.webp)
The options can be collapsed to free more space on the 7-inch display.
The e-reader has two physical buttons for turning pages.
I'm using them to scroll down when I'm writing and I reach the end of the screen.

Another habit that I have is writing marginalia and visualizing what's being described in the text to understand it or picking a problem that is described and trying to solve it before looking at the answer.
But when the screen is showing the book there's not enough space left for this.
If I increase the margin space too much, there's less space for the book itself, and there's not much space on the screen to write and read anyway.

Then I thought of the following ideas:

- Place the whole book in one column on the canvas with the option to drag the text to the side and have more space.
- Select part of the book, stick it to the top of the view, and have the canvas below it. This is Useful for solving a problem because I can see the problem at the top and I don't run out of space because I can move around in the canvas.
- Just normal drawing around the words. The only use I have for this is to write "(" and ")" around some text and the text is highlighted.

The following is for having the text on canvas:
![marginalia-demo-3.webp](marginalia-demo-3.webp)

And this is the view for making a drawing about a section of the book:
![marginalia-demo-4.webp](marginalia-demo-4.webp)

***

Finally, I want to be able to sync these drawings to my computer in the same folder where I keep the rest of my notes.
It's important to me that these notes are editable.
For example, if there's a text box, I can change the text later by clicking on it.
But with formats like PNG or PDF it's hard to edit something once exported.

Also, before building I looked into what's currently available.
For KOReader there are [mysticknits/pencil.koplugin](https://github.com/mysticknits/pencil.koplugin) and [EmirErtorer/ink-away.koplugin](https://github.com/EmirErtorer/ink-away.koplugin).
These are nice, but in the first one the notes stay on the device, and in the second one the note can reach the computer as a finished note and I cannot keep working on the same note in both computer and e-reader.

And if I want to spend more money, there's [reMarkable](https://remarkable.com/products/remarkable-paper/pure), which looks impressive.
So I talked with a colleague who had one to see how is the experience.
The drawing feels nice on it. But for syncing you only get the files on the ReMarkable app. So you have to manually export the files from the app to have them on the computer.

I'm looking for syncing with following characteristics:

- It must be two way so I can sketch something on the tablet, then type or attach an image to it from the computer. I still want the note on e-reader so if I'm out I can continue my writing on the e-reader.
- preferably happen offline.
- Happen automatically and not by selecting notes to export. I want to feel this note is part of my other notes not something that I have to move there.

---

The drawings are saved in [Excalidraw format](https://plus.excalidraw.com/docs/sdk/codebase/json-schema).
The file contains JSON and it's easy to sync it in real-time because the device can send newly added elements as JSON to other device.

The file format plays a big role in making syncing easier.
Its format is also something that stores the raw drawing. So if I want to edit on the computer everything is editabl
And Excalidraw has a great web editor, and I can edit the note on my computer.

***

When my e-reader and computer are connected to the same Wi-Fi, they sync over the local network.

To make the connection secure, the first time I connect e-reader with a computer I have to pair them together.
One problem with this method is that the computer does not have a stable IP address on the local network.
So the e-reader broadcasts a message to the network, and the computer replies back, and e-reader finds the computer.
This solves the problem with entering IP address on the e-reader.

When the power off button is pressed on the e-reader, it checks if the computer is connected and synchronizes.
Then I don't need to press sync often because they sync at least once a day when the devices are together.

When the e-reader and the computer are connected, they exchange notes.
They also sync when I'm editing the note and both devices are connected.
This allows me to show the sketches on the computer as I draw them, for example when sharing my screen in a call.

There's not a lot of complex conflict resolution here because I mainly work in one device at any moment. They just need to share what's new on each device with each other.
The elements inside the canvas have an creationAt attribute and that can help to detect what is new.

## Bonus: Reading Bookmarked URLs on the E-reader

The same local syncing trick can be applied for another thing I really wanted: reading web articles on an e-reader.
It deserves its own post, but the idea is to use [Obsidian Clipper](https://github.com/obsidianmd/obsidian-clipper) to save pages as markdown.
And I have a program on the computer that sends them to the e-reader.
When I read them on the e-reader, it tells the computer the reading progress.

Syncing the reading list is simpler than syncing drawings because the e-reader always has whatever files are in the reading list in the computer.
The e-reader only sends back notes and saved links, and the computer applies them to the files.

## Acknowledgements

- [KOReader](https://koreader.rocks/) for amazing software.
- [Excalidraw](https://excalidraw.com/) for the file format and great sketching software.
- [This post](https://kevinlynagh.com/kindle-games/) helped me with organizing my writing.

Thanks to Farbod for reading a draft of this Post.
