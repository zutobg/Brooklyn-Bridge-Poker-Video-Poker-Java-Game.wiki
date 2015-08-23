<div align="center">
<h1>Brooklyn-Bridge-Poker-Video-Poker-Java-Game SRS</h1>
<h3>August 11, 2015</h3>
<h2>Video Poker Java Game</h2>
</div>

### 1.0. Introduction ###
_**1.1. Purpose**_  
The purpose of this document is to present a detailed description the Video Poker Java Game with UI (called Video Poker Game, Video Poker or simply **Poker**). It will explain the technology used, the purpose and features of the game, the interfaces of the game, what the game will do, the constraints under which it must operate and how the game will react under different conditions by the game rules or the player itself.

_**1.2. Scope of the project**_   
This project will be a platform independant game that has ability to run on **PC** with a **java** engine. The target audience are those, who are familiar with basic poker hands rules and want to spend their free time applying their knowledge into simulated reality. The game is **one player only** and can be played on the local machine of the player using java runtime environment, jre, or simply **Java**.

_**1.3. Overview of Document**_   
The next chapter, the **Overall Description** section, of this document gives an overview of the functionality of the product, what has been developed by now (August 23th) and what need to be developed in the future. It describes the informal requirements and is used to establish a context for the technical requirements specification in the next chapter.
The third chapter, **Requirements Specification section**, of this document is written primarily for the developers and describes in technical terms the details of the functionality of the game.
Both sections of the document describe the same software product in its entirety, but are intended for different audiences and thus use different language.

### 2.0. Overall description ###
_**2.1. System Environment**_  
![System Environment](http://i.imgur.com/PFjVHFi.png)   
<p align="center"><b>Figure 1 - System Environment</b></p>

The Game has one active actor and one cooperating system. The player make a action and the system respond with an answer. The **player** has an access to the System options, depending on which state of the game the player is. The **System** answer with an action, depending what choice the player is making. 

_**2.2. Functional requirement specification**_   
_**2.2.1. Use Case 1 (Accessing the system)**_    
The system is accessed through the [jar](https://www.dropbox.com/s/1flkhpop5hem6lb/Poker.jar?dl=0) file. It consist of everything the player need in order to play the game.

_**2.2.2. Use Case 2 (Before game player options)**_   
Once the game is started through the jar, player has 2 options - to start playing the game by pressing "New Hand" button on the bottom left side or to exit by pressing "Exit" button on the bottom right side(the player can exit also with pressing "X" on the Brooklyn Bridge Poker Interface Window on the top right)

_**2.2.3. Use Case 2 (Gameplay)**_   
When the "New Hand" is pressed we have  
1. New Hand button is becoming inactive  
2. Deal and Change button appears  
3. Cash label and a field showing player money appears  
