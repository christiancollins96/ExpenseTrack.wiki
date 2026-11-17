# App Design Guide

Here I explain what I learned about app design this week and show how each idea applies to ExpenseTrack, the Android app described on the [Home](Home) page. 

## Why App Design Matters

App design is the planning of how an app looks, how it behaves, and how people move through it. The people involved are designers, developers, testers, and most of all the users. The work covers the layout of each screen, the links between screens, the words on the screen, and in some apps a voice conversation. Design should start early. Google (n.d.-a) says clear and well researched requirements help a team avoid major changes after design and development are finished. It matters on every device the app will run on, and Babich (2018) points out that Android runs on screens with very different sizes and pixel densities. Teams plan with Material Design, wireframes, prototypes, and user testing because a well designed app is easier to use, works for people of all abilities, stays consistent, and costs less to build and maintain. ExpenseTrack is made for students and young workers who log small expenses quickly, so each screen has one clear job.

## Android Design Basics

Babich (2018) starts with Material Design, Google's visual language for Android. Following it makes an app feel familiar. He warns that custom components that differ from it add to the user's mental effort and cost more to design and build. ExpenseTrack uses a bottom navigation bar and a round plus button on the Home screen, and both are common Android patterns.

Babich (2018) also stresses visual hierarchy, which means the most important content stands out through grids and whitespace. On the ExpenseTrack Home screen the budget summary sits in a large box at the top and the recent expenses sit below it.

Accessibility means people of all abilities can use the app. Babich (2018) gives the W3C contrast ratios of at least 4.5 to 1 for small text and 3 to 1 for large text, and he says sound and motion effects should be optional. I will check the colors in ExpenseTrack against these ratios when I move from wireframes to finished screens.

Android devices vary, so Babich (2018) recommends density independent pixels, written as dp, instead of px. Without them an icon can look large on a low density screen and small on a high density one. He also suggests testing on different hardware, since not every user owns a high end phone. He ends by saying designers should prototype, test with real users, and keep a record of every iteration, including the failed ones, so the same mistakes are not repeated.

## Wireframes

A wireframe is a simple drawing of a screen that shows where things go. It uses boxes and labels instead of colors, images, and final fonts, so a team can discuss layout and flow before writing code. A low fidelity wireframe, such as a hand sketch, is quick to make and easy to throw away. A higher fidelity wireframe, such as one built in Justinmind, is neater and shows how screens link together. Wireframes usually show the main areas of a screen, the navigation, the buttons, and the content blocks. They cost far less to change than code, which is why they come before it. After wireframes, a team builds a clickable prototype and tests it with users, as Babich (2018) advises.

### How to make a wireframe

1. List the screens the app needs and the one job of each screen.
2. Sketch each screen by hand with boxes and labels.
3. Place the navigation so the user can always move between the main screens.
4. Rebuild the sketches in a wireframe tool and link the screens.
5. Show them to a user, note what confuses them, and revise.

### ExpenseTrack wireframes

I sketched the four ExpenseTrack screens by hand and then rebuilt them in Justinmind, as shown on the [Home](Home) page. Home has a budget box at the top, a Recent list, and a round plus button. Add Expense has fields for amount, category, date, and note, with a Save button. History lists expenses under Today and Yesterday. Budget has a monthly amount field, a Save budget button, and a box for each category. All four screens share the same bottom bar with Home, Hist, and Budg.

### What I would improve

Looking at the wireframes again with this week's ideas, I found four changes for the next version. The bottom bar uses the short labels Hist and Budg, and full words would be clearer if space allows. The Budget screen says Air while Home says Airtime, so one label should be used everywhere. The category boxes on the Budget screen have different widths, and equal widths would follow the grid idea from Babich (2018). The Home screen shows a budget of 20,000 without a currency, so users may be unsure of the unit.

## Google Interactive Canvas Design Guidelines

Google (n.d.-b) says Interactive Canvas design has two parts, the conversation and the user interface, and an action built with it is best seen as a conversation with helpful visuals. The conversation is designed first. Users should be able to do the same things by touch and by voice where possible, the main path should work by voice alone, and the action should still work when the sound is off, for example through transcripts. Long spoken answers should be avoided to keep the mental load low.

For the interface, Google (n.d.-b) asks for responsive designs that work in portrait and landscape on small and large screens, concise content, and visuals that add to the spoken output instead of repeating it. It also advises keeping critical information away from the bottom of the screen on phones, because the transcript of what the user says appears there. Errors should also be handled visually inside the conversation.

Some requirements affect layout. Every Interactive Canvas web app has a header at the top that takes 56 dp on mobile, 96 dp on the Home Hub, and 120 dp on a smart display, and nothing important should sit behind it. Google (n.d.-b) also says these apps cannot store data locally or use popups and modal windows. For smart displays it asks for text of at least 32 pt for main text and 24 pt for secondary text, and for one touchpoint at a time, since the user may be across the room. Google (n.d.-b) offers a downloadable design template as well, which fits the wireframe step.

ExpenseTrack does not use voice, but the same thinking applies. Each screen has one main job, content stays short, and nothing important sits where it could be hidden.

## Conversation Design Topics

Google (n.d.-a) lists twelve topics on its conversation design site, and each one plays a part in planning how users and an app talk to each other.

1. **What is conversation design?** Explains the field that joins voice interface design, interaction design, visual design, motion design, and UX writing.
2. **Learn about conversation.** A short course on how people talk, so the design feels natural.
3. **How do I get started?** Gives an overview of the design process.
4. **Is conversation the right fit?** Helps decide whether a conversational design suits the product.
5. **Who are your users?** Gathers clear requirements early.
6. **Who is your persona?** Creates a persona, a tool that keeps the voice of the app consistent.
7. **Draft a conversation.** Uses sample dialogs to test ideas before building.
8. **Design for multiple devices.** Scales the design so it works wherever users are.
9. **Style guide.** Keeps the language conversational and the copy consistent.
10. **Conversational components.** Covers the building blocks of prompts.
11. **Error handling.** Gets users back on track quickly, since one poorly handled error can outweigh many good interactions.
12. **Visual components.** Shows when and how to use cards, carousels, and lists.

## Snow Pal Walkthrough

Google (n.d.-c) teaches Interactive Canvas through a game called Snow Pal, a version of Hangman. The player guesses letters in a hidden word, and the Snow Pal melts a little with each wrong guess. Google also notes that Conversational Actions were deprecated on June 13, 2023, so the codelab works best as a learning example.

Snow Pal has three parts. The Conversational Action understands what the user says. The webhook holds the game logic, such as checking a guess. The web app shows the visuals and animations. The steps below follow Google (n.d.-c).

1. Set up the tools. Turn on the Web and App Activity permission, install the gactions and Firebase command line tools, and clone the starter code, which has folders for the web app, the conversation, and the webhook.
2. Create the Actions project. Choose the Game card, pick a blank project, and save the Project ID. A billing account must be linked to deploy the webhook with Cloud Functions.
3. Deploy and connect. Deploy the web app with Firebase hosting, add the web app URL and project ID to the project files, push the project with gactions, deploy the webhook, and test in the simulator.
4. Add guess logic. The webhook sends a Canvas response with a CORRECT_ANSWER or INCORRECT_ANSWER command, and the web app updates the word or the Snow Pal.
5. Add win and loss logic. The webhook checks whether the player has won or has passed the maximum number of wrong guesses, then sends WIN_GAME or LOSE_GAME.
6. Add play again. Saying "Play again" triggers an intent with a Canvas response, and the button on the screen calls sendTextQuery so touch does the same job.
7. Update the PLAY_GAME built in intent by adding a Canvas response with the web app URL, so a user who says "I want to play a game" can start the action.
8. Debug and clean up. Turn on the debug overlay in main.css and delete the project afterward to avoid charges.

Three ideas matter for design. The screen and the conversation stay in step through Canvas responses, and the web app sends its state back with setCanvasState so the next turn knows what is on screen. Touch and voice reach the same result, which follows the guideline about equal abilities. The three parts also keep the visuals, the conversation, and the game logic separate.

A wireframe for Snow Pal would show three states, the start screen with a Start Game button, the game screen with blanks for the word and the Snow Pal, and the end screen with a Play Again button. Drawing them first shows which buttons need a matching voice command.

## Infrastructure Planning

Aravamudhan (2020) lists ten infrastructure considerations for digital projects. They are continuous improvement, going serverless, loose coupling, thinking about failure, using managed services, monitoring, security, logging, cost control, and load balancing. His examples use Amazon Web Services, and he says similar services from Microsoft or Google can be used.

Several points apply here. ExpenseTrack keeps its data on the phone, so most of the cloud advice does not apply yet. Continuous improvement still fits, since Aravamudhan (2020) says fast delivery of new versions should be at the heart of application design, and my Future Improvements list is a plan for that. Thinking about failure fits too, because he says designing for failure makes an application more stable. For ExpenseTrack that means checking for an empty amount or a missing category before saving, and for Snow Pal it means handling a wrong or unclear guess. If I add the optional cloud backup, his advice on security applies, including protecting data at rest and in transit. In the walkthrough, Cloud Functions and Firebase hosting follow the serverless idea he describes, and the billing warning in the codelab is a reminder to watch cost, which is his ninth point.

## References

Aravamudhan, S. (2020, April). *10 key digital infrastructure considerations*. Cognizant. https://ideacouture.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf

Babich, N. (2018, April 30). *The beginner's guide to Android app design*. Mockplus. https://www.mockplus.com/blog/post/android-app-design

Google. (n.d.-a). *Conversation design*. https://designguidelines.withgoogle.com/conversation/

Google. (n.d.-b). *Design guidelines*. Google for Developers. https://developers.google.com/assistant/interactivecanvas/design

Google. (n.d.-c). *Build an Interactive Canvas Action for Google Assistant with Actions Builder*. Google Codelabs. https://codelabs.developers.google.com/codelabs/builder-canvas