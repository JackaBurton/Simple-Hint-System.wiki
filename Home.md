# Simple Hint System Wiki   

## Getting Started  

In order to start using this plugin, you first need to know how it works!  

- First, open the folder labelled "Blueprints"  
- Second, drag the blueprint object called "BP_Hint" into your scene  
- Third, click on the blueprint object and select in the details panel "BP_Hint(Self)" and you can see all the options you will need  

This document goes over each of the available features in order of their appearance in the details panel.   

## Hint Contents

**Screen Position:**  
Controls the on screen X and Y positions of the text box Widget.  
**Hint Text**  
Write what you want to appear in the text box widget  
**Text Size**  
The size of the text that you wrote in Hint text  
**Outline Size**  
The amount of outline you want around your text (may not work very well with custom fonts)  
**Letter Spacing**  
The space between characters in Hint Text  
**Text Color**  
The colour of the text in Hint Text  
**Outline Color**  
The colour of the outline surrounding the text you wrote in Hint Text  
**Font**  
The font that gets used for the Hint Text, the plugin comes with 4 custom fonts in the font folder, however you are free to add your own too!  

<img width="93" height="122" alt="image" src="https://github.com/user-attachments/assets/f8fac720-07f5-4345-aee0-8f36ac6cd815" />
<img width="559" height="57" alt="image" src="https://github.com/user-attachments/assets/1e2305fa-8319-4931-8170-a48d48aa0e3b" />

**Box Color**  
The colour of the text box container widget  
**Box Image**  
Replaces the default rectangle text box container with a custom image, there are a few included with the plugin, however you are free to add your own too!  


<img width="89" height="119" alt="image" src="https://github.com/user-attachments/assets/98e94c03-c254-4d90-9f32-f7a400570001" />
<img width="556" height="56" alt="image" src="https://github.com/user-attachments/assets/20d67faf-2a6e-4862-9b5a-4ab5df6c2c73" />  

**Fade in?**  
Adds a fade in effect animation when the widget is added to the screen  
**Fade out?**  
Adds a fade out effect animation when the widget is removed from the screen  

## Hint Box

**Hint Box**  
Toggles on / off the physical static mesh object in the game world, use if you want to only use the trigger box and no static meshes  
**Box Object**  
where the static mesh of the Hint object is stored / changed. Can be switched to whatever static mesh you want!  

<img width="560" height="58" alt="image" src="https://github.com/user-attachments/assets/86e10491-2e46-4341-b7c3-8638f208a98b" />  

**Collision box scale**  
Controls the scale of the collision box that controls the appearance and removal of the hint widget, has options for X, Y and Z.  
**Rotate**  
Toggles the rotating animation of the box object static mesh.  
**Bobbing**  
Toggles the bobbing up and down animation of the box static mesh.  
**Top location**  
The position where the box stops moving up during the bobbing animation  
**Bottom location**  
The position where the box stops moving down during the bobbing animation  

## Image  

**Image Toggle**  
Toggles on / off the profile image that can be attached to the left side of the text display box widget. (good if you want to have someone talking!)  
**Image 2D**  
The profile picture image for the text display box, there are a few pre-made ones included in the plugin, but feel free to add your own!
  
<img width="415" height="172" alt="image" src="https://github.com/user-attachments/assets/04633eab-a8b2-4591-b5c4-c63770bc6680" />
  
##Glow  

**Glow?**  
Toggles on / off a point light inside the hint box mesh to provide a glowing effect for darker places (won't work when there is no Box Object mesh)  
**Brightness**  
Sets a brightness number value to increase / decrease the brightness of the glowing effect.  
