# Living Document
This document serves as a journal of sorts. It will capture my though processes, why I decide to do certain things, and how I am thinking about this project. 
I plan to update this whenever necessary as I am working on this project. 


## 7/7/2026

### The project 
I want to make some sort of device that looks at a pokemon card, and can sort it based off of some sorting criteria. I know this is an extremely ambitious project so I need to break it down into parts. 

The first part is developing a computer vision system ( which can later be deployed onto some sort of raspberry pi type device ) that can look at a pokemon card and get relevant information off of it. I want to be able to get both the pokemon name and the type of the card, and both of these pieces of information are in consistent places on every single card, the upper left and the upper right corners respectively. I also want this to be a lightweight solution since I would like to deploy it onto something like a raspberry pi with a camera attached eventually. 

I was considering using a model like yolo26 or yoloe to actually detect the card first, and then once a card is detected we can get the name and and the type through other computer vision means by looking at specific regions within the bounding box. 

From this though process some basic questions arise: 
1. How to train the model
2. how to crop an image once a card is detected ( this may not be necessary for the final product, but it feels like good practice to consider edge cases like if the card isn't perfectly aligned. )
3. What models do I use to get the information off of the card once it is detected and cropped

I should also mention, probably to my detriment, but I want to avoid using generative AI as much as possible for this project. The point of this project is to learn, and if I just start vibe coding everything, I fear I will not actually learn anything but rather I would just be able to say "I know how to vibe code"

The point of this project is also to have fun and to try and create somethingI ampassionate about. This all came about because I was sorting some bulk and I was getting tired of it, and remembered that smart shoes exist in casinos, so surely there is some sort ofautomatic card sorter that can be made here. 

This idea has alrerady sparked some other fun projects that can be spawned off of this once I have the basics working. for example, some sort of actual pokedex type application, where users can use there camera when they "find" pokemon in the real world and then add it to their pokedex ( think like the anime, where the pokedex entry could pop up and display more information if the user so chooses. )

### Now to address the questions 
1. First, I need to see if yoloe can just detect the card. if yes, then we can just close off the vocabulary and use yoloe model to detect the actual card. If no, then we can use the downloaded dataset to hopefully train a yolo model to identify pokemon cards. 

2. This is the one That I need to do more research into. I suspect that there is some simple way to do this using open cv, or other image libraries, but I just don't know how to implement this in practice. 

3. I suspect for the card type, I will need a custom model. I could potentially play around with yoloe again here and use image detection, which may be the most straightforward way to approach that. for the pokemon name, I have begun looking into Tesseract and other OCR models rather than investigating generative models, since I do think with proper preprocessing of the image it should be fairly easy to pull the pokemon name. But again some further investigation is required here. 
