# Learning-Journal-2
Second Year (Retake) Learning Journal, for me to understand my problems better, report them, problem solve, and have logs.

## 24/11/26 ##

`Working` on the First component today, I have been trying to improve my familiarity with the new Unity Input System, so that is what this component is.

One of the big issues I had was always forgetting the "using UnityEngine.InputSystem;" Declaration at the top of the script.

Another issue I faced consistently, was whenever I learned in class or at home, I would be able to pull the inputs off, then would not be able to remember the syntax, so my way to fix this was doing the research on my laptop, and now I bring my laptop, which keeps me consistently refreshed on the syntax.

I learned the Input system through a peer, Johnny Burkett, he assisted in making a small mock up that could help for this project, I am currently working on moving that mock up into unity

An area I would have struggled majorly is the syntax inside the brackets of the input functions

    void OnMove(InputAction.CallbackContext ctx) 

This was not something I would've remembered, and I understand it is to reiterate to the computer to check the input action for this line of code when we se the ctx reference, it still isn't something I am confident saying needs to/not be there.

Also in incorporating the script to my computer, I ran into small issues like my projects InputActions and Action Maps where named differently, so copying the script exactly wouldn't work, and it's why when coding, you are much better off retyping line by line, as apposed to copy Pasting, because copy pasting will have you understanding much less! This way I just looked to see when issues arise and tried to figure out what the differences where and nail them down.
The specific issues where that the names being slightly different but all named similarly, I was often unsure of what certain names referred to, for example, in my example code I have and Action Map called "Player" but on this unity scene it was called "Movement" etc etc.

Once I had gotten the movement working I have now run into a bug, the object seems to be rotating whenever I move, I have a theory as to why, when working with Johnny, he recommended I use Linear Damping, and whilst I am, I turned it up quite high as the character was moving far too quickly, this may be having an affect on the rotation? 

- So I was wrong, I turned off the Linear Damping, and turned the speed down to 1, and not only did the rotating persist, it actually worsened, I must continue to debug Until I find out why this is happening.

I did not figure out WHY the character was continuously rotating, but I figured out a way to get around it, freezing the rotation through the rigidbody completely, now I did have a concern as to whether or not this would stop all rotation, or just the physics based rotation. 

Now unfortunately I did have a solid idea on how to work on this, but I had an issue with how to execute it, I tried making it so that when pressing a key, it set a rotation value, then in fixed update, running the following code:

    Quaternion deltaRotation = Quaternion.Euler(eulerAngleVelocity * Time.deltaTime);
    rb.MoveRotation(rb.rotation * deltaRotation);

The issue was when I pressed the key it was assigning a value, and then never unanssigning it, I tried moving code around to change this but it took me a while to realise, and I only did because Paul came over to help, that I am reading a float in the function that is called when you press the key, so I can move this to the line that assigns the number, and times that number by the float, as it is always 1 or 0, if its times by 0, it stays at 0, and if it is 1, it actually assigns it, genius I say.

Another thing I worked on was Swapping Action Maps, as the player pressing pause and disabling the player action map, enabling the UI one, and the real fun part was swapping back
see a lot of games have certain actions be activatable through multiple different methods, such as closing a menu with an x on the screen, or pressing the standard return button (B/X/A) so I tried making the resume game button also trigger the input function, but this didn't work as those functions won't show up for the button, so instead if you press the key that would resume, the script just runs a separate function, and that function can be accessed either through the key OR the UI Button. This worked flawlessly and I was very happy.

Currently Running into an issue where I would like to be able to use the UI buttons with more than just the mouse, with the arrow keys too, pressing any would select one, but I cannot seem to find out a way to do this

closest I can manage is selecting a button by default, I could theoretically have it so you could press a key and then go to the designated button, but that crumbles when you have any more than two buttons on screen, I have seen an idea of assigning a value, and ID to each button, and each time you press a navigation button it either adds 1 or removes one from your id, meaning you'll go to either the button above you always, or below you always, not entirely sure how to assign these values though, I am going to give it an attempt 

After trying what I could, I couldn't find a way to make the button recognise that its number is X, and so I could never get the game to select the correct button when I told it what number to go to. It wasn't a failure in syntax, instead in logic, which means I need to figure out a way to get it to assign said number.

As a retrospective I realised that my naming conventions where poor, instead of using the "On" prefix, I just changed the names to be more hyper specific, which sometimes is clear, and other times is actually less clear
For example sometimes I wrote "XKey" instead of "OnX" which could be referring to the key itself, when in actuality its a function, so I am going to change all further names to use the On prefix. Below is what I currently have



<img width="580" height="375" alt="image" src="https://github.com/user-attachments/assets/8b1ce880-37ea-4788-888e-cb109f5d7228" />


In Conclusion, this component was incredibly easy, I was making it much harder in my head, and so I am glad I tackled the task to get it done in the end. The Syntax is often something I struggle with heavily, so learning this not onlymade me capable to complete it now, but I actually have taken the steps to make sure I can never forget, as I have created a personal folder on my Hard Drive called "Code Valut" and this is storing many examples of mechanics and functions I may forget in the future, with comments scattered throughout. I copied this script and added it to my vault as to never forget small things such as syntax.

<img width="915" height="120" alt="image" src="https://github.com/user-attachments/assets/8110d97e-033e-4f12-aef9-b99ca301fd73" />

<img width="915" height="98" alt="image" src="https://github.com/user-attachments/assets/25ec832d-619f-428a-8f5d-529c59d32e5d" />

<img width="908" height="102" alt="image" src="https://github.com/user-attachments/assets/cb95ee4d-6da8-45c6-a38e-ae9f9ea9edf1" />

I only wish I had tested more input devices such as controllers, to make the most of the system. Ammending any issues if inputs aren't as smooth, and possibly working seperate Action Maps. something to work in on the future!

## 26/11/26 ##

Started working on a weapon swap component, as the component only has the weapon swap, I decided to keep it all in one script (Even though arguably I probably shouldn't have). Started by using what I learned from the previous component, reinforcing the learning, as it's the New Unity Input System, and I need to be able to debug two buttons. 

I had these lines originally.

        void OnEnable()
        {
            playerInputs.Enable();
            playerInputs.Player.Shoot.performed += Shooting();
            playerInputs.Player.Shoot.canceled += Shooting();
            playerInputs.Player.Swap.performed += OnSwap();
            playerInputs.Player.Swap.canceled += OnSwap();
            playerInputs.Player.Reload.performed += OnReload();
            playerInputs.Player.Reload.canceled += OnReload();
        }

It took me and a couple friends to notice what was wrong lol, but once I caught that I do not need to open and close brackets after calling the function (Which by the way is confusing because whenever you call a function manually, you always do, but I digress), it was smooth sailing from there.

As you can see, I added shooting, just the smallest functionality, a counter that goes down every time you click, this is here so when the ammo runs out, the game forces the weapon swap if you try to fire again. Currently if you run out of ammo, it instead forces a reload as seen below:

        void Shooting(InputAction.CallbackContext ctx)
        {
            if (Ammo >= 0)
            {
                Ammo--;
            }
            if (Ammo <= 0)
            {
                StartCoroutine(Reload());
            }
        }
        
        void OnReload(InputAction.CallbackContext ctx)
        {
            if (Ammo <= 0)
            {
                StartCoroutine(Reload());
            }
        }
        
        private IEnumerator Reload()
        {
            yield return new WaitForSeconds(2f);
            Ammo = maxAmmo;
        }
        
This is letting me reload, both on command and when I run out of ammo in the current magazine, plans are to add a limited number of magazines, and once those are out, the weapon swap is forced.

The current focus is on moving the weapons in and out of location, making a baseline switch where the weapons teleport in and out, testing if the script doesn't run into any issues swapping ammo types etc etc.

## 04/12/26 ## 

// Working Here Right Now!!!

Instead of finishing the previous component, I do not have access to, I instead started a new one, that being ability control and swapping 

With the help of a peer, I created a camera holder, and placed the camera inside of it, I created a empty called orientation, and another called cameraposition, this  lets me have a reference to where the camera should be, and be looking.

we create multiple floats called mouseX and mouseY, and after, we use a line

        xRotation = Mathf.Clamp(xRotation, -90f, 90f);

This makes it so I cannot look any more than straight up or down

    cam.transform.rotation = Quaternion.Euler(xRotation, yRotation, 0f);
    orientation.rotation = Quaternion.Euler(0f, yRotation, 0f);

This is the lines that references the objects so we can actually rotate the camera

it was all much simpler than I expected, I have copied this for later use!!!

Moving on we are not going to design the abilities, starting with creating basic UI to show what is available and selected.

I created a UI element with a panel, and 4 buttons in it, these buttons each had a small line that let you know it was pressed.

When setting the system up, I made it so you could bring this menu up by pressing Q, this was intended to simply be; Press Q, and the menu appears, press it again, and it disappears. But somehow that's not how it worked...

When I actually pressed Q, instead it only lasted for as long as the Key was held down, disappearing once let go. This was because of these lines: 

    void OnDiceMenu(InputAction.CallbackContext ctx)
    {
            if (diceMenu.activeSelf == false)
         {
            diceMenu.SetActive(true);
        }
    else
        {
            diceMenu.SetActive(false);
        }
    }

Essentially, because of how I have been taught to set up the unity Input system, I put in the OnEnable function ".performed" & ".canceled" after every input name, but what this is doing, is calling the function on both 'Performing' the key, and 'Cancelling' the key. So as soon as I let go of Q it was re-running the function, checking if it's false, it isn't false, so it sets it false. 

Now we have to make the abilities do things, originally I planned on having two of them alternate between burst fire mode and fully automatic, but I have realised that this is a task I can save for putting the components together as it sort of requires the gun I made in a previous component.

From here I plan to add 4 abilities, simple ones:

- Instantiate a Cube for Dice 1

- Instantiate a Sphere for Dice 2

- Super Jump

- Teleport slightly forward

I have only used Instantiate a small amount, so I looked up the unity documentation, it gave me this line:

    Instantiate(myPrefab, new Vector3(0, 0, 0), Quaternion.identity);
    
so I know from this the way it goes is: The thing you are instantiating (in this instance "MyPrefab") then it's where it's instantiating (which you can do through a new vector3 or a transform.rotation) and then the rotation, which whilst I don't understand quaternions, am pretty sure I can just plugin a different rotation, as long as I give it a direction I want to look at, with all of this, I applied this to my lines of code, using the previously set up "orientation" & "cam" with these line

    Vector3 spawnPos = orientation.position + cam.transform.forward * spawnDistance;
    Instantiate(Cube, spawnPos, orientation.rotation);

this worked perfectly! the only stipulation was originally I put cam.transform.rotation instead of forward, and kind of brute forced options until forward worked.

next is making it so the abilities only trigger when selected and not the other ones.

Originally, my plan was to create 4 booleans and set them to true when selected, and the rest to false when not, but I was around an alumni programmer, so I asked if there was a simpler way to do this, and we went down a different root.

What we did instead, is create an abstract class, and reference it in the player script, it triggers whatever ability is selected, and the code for that is in a separate script. 

below is the code he made, and took me through line by line

    private Ability _currentAbility;
    void OnAbilityUse(InputAction.CallbackContext ctx)
    {
        if (!_currentAbility) return;
        _currentAbility.TriggerAbility();
    }
    
    [SerializeField] private Ability[] abilities;
    
    public void ActivateDice(int value) // Parameter that passes a value through that will be used
    {
        if (abilities.Length < value) return;
        _currentAbility = abilities[value]; // Set current ability to the corrosponding value in the abilities list
        Debug.Log($"Selected Ability {_currentAbility.name}");
    }
    public void DeselectCurrentAbility()
    {
        _currentAbility = null;
    }

I followed along, and understand all of this, the main important part is we created an array called abilities, this lets us know what ability to use, which is sorted through the unity UI button events. Once we know what ability we have selected, we run it in OnAbilityUse, which triggers a function in another script, we assign those scripts in the inspector and then it runs it! which, for the first ability, lets me spawn an object.

## 05/12/26 ##

Some of the other issues I had:

- I needed to have a Dice UI Element multiple times, I duplicated a button several times, but this made the buttons only ever highlight the main one, because the way it works is it assigns a png to the button, and when I duplicated the object, it didn't update the png to the new button. This was a simple fix

- I unnecessarily had 2 of the same script, I was trying to have one of them have one variable to be set to a particular object, but instead, I used one script and had an array of objects (Really learning arrays this component!)

- I tried and gave up on having a system that could let you switch between the press interaction & hold Interaction, there seems to be some support for it in unity, but I ran into no end of issues and decided it was not worth it.

Finishing this component I return to the second one!

I was having an issue where the weapons wouldn't go back to where they are supposed to, it was because this function:

        void OnSwap(InputAction.CallbackContext ctx)
        {
            if (weapon1.activeSelf)
            {
                weapon2?.SetActive(true);
                weapon2.transform.position = weaponReadyPos.position;
                weapon1.transform.position = weaponHiddenPos.position;
                weapon1?.SetActive(false);
            }

            if (weapon2.activeSelf)
            {
               weapon2?.SetActive(false);
               weapon2.transform.position = weaponHiddenPos.position;
               weapon1.transform.position = weaponReadyPos.position;
               weapon1?.SetActive(true);
            }
        }

Essentially the code was running so many times that it doesn't do anything at all, this was because... Voodoo

I fixed it by adding "return;" at the end of each if statement

## 06/12/26 ##

Component 4 is going to be level select, you have a dice, interact with it, and when you do, you pick from 6 options, and that determines what the level will contain.

Starting the project out, I worked on making the Dice have a piece of UI attached to it, I initially was going to have it just overlay over the players screen, but I quickly wanted to see if it making it physical in the world space was possible, and it was not only possible, but incredibly easy, simply ticking the "Worldspace" option on the canvas, so now the UI appears in front of the Dice.

I assigned 6 buttons, and used a layout group to have them spaced evenly. I had to mess around in the editor to make it work, but learning from the last component made this MUCH easier!

Moving forward, I added a trigger zone in front of the cube, this trigger zone checks if the "interactBool" boolean is true, if it is, then it makes the UI appear. This was my way of making the menu pop up when I press E, but the issue is that the bool doesn't ever become untrue, I want to make it so the bool can only become true whilst in the trigger, but I am not entirely sure how to do this, I will most likely reutrn to it when making the full component, as in this component, movement is not possible. So there is no need to fix it.

So I made the trigger zone by adding an empty object to the cube, and giivng it a box collider where the player is set, and setting "isTrigger" to true. There was an issue though.

    void OnInteract(InputAction.CallbackContext ctx)
    {
        interactBool = true;
    }
    
    public void OnTriggerStay(Collider other)
    {
        if (other && interactBool)
        {
            levelDiceMenu.SetActive(true);
        }
    }

This code is what wasn't working... Now I debugged this for like 10 minutes, and was losing my mind over why it wasn't working. I placed a Debug.Log in as many places as possible to figure out why it wasn't running, and found that nothing in OnTriggerStay was running, so I double checked it was a "isTrigger"... It was. after a while I took to the internet to understand how OnTriggerStay works, see if I was using it wrong, and I only found proof I was.

On a hunch I tried googling if OnTriggerStay needed any prerequisites, and It turns out It does, The object inside the trigger zone needs a rigidbody, I vaguely remembered this and checked, the player has a rigidbody...

Finally I found the issue out. So basically, Unity seems to run a check to see if both objects have a rigidbody or not, it checks the object inside the zone, but it also checks the object creating the zone, which was a child object, it saw that that object didn't have a rigidbody, and for a reason I do not understand, it tried to merge the parents rigidbody with the child... but the parent also did not have a rigidbody, so unity just got confused and refused to do anything... Which to me makes especially no sense as the object inside the zone DOES have a rigidbody, and I even tested this, but for some reason unity doesn't like it when the trigger zone is involved, I included a Video of this in the google Drive Titled "Unity's TriggerZone Mishap" as proof. 

Next up is my big Switch case.

So in my previous components, I had a decent amount of help from better programmers, I tried to learn the techniques they used, and apply them on my own, two of them are prevalent here, one was creating an int value inside of a funcition, and the other was just genreally using switch cases. You can see my code below

    public void DicePress(int value)
    {
        switch (value) 
        { 
            case 0:
                Debug.Log("level " + value + " Chosen");
                break;
            case 1:
                Debug.Log("level " + value + " Chosen");
                break;
            case 2:
                Debug.Log("level " + value + " Chosen");
                break;
            case 3:
                Debug.Log("level " + value + " Chosen");
                break;
            case 4:
                Debug.Log("level " + value + " Chosen");
                break;
            case 5:
                Debug.Log("level " + value + " Chosen");
                break;
        }
    }

The int value thing confused me at first, but it is so simple, it literally is just a number that the function recognises, and can be used in the inspector, so much like the previous component, each button has an int value assigned to it, and depending on which is pressed, that value is sent to this switch case, and ran the appropriate case. It was so much simpler then I realised.

The plan from here was to instantiate prefabs based on transforms in the scene.

Below is one of these examples

    switch (value) 
    { 
        case 0:
            Debug.Log("level " + value + " Chosen");
            Spawn1.SetActive(true);
            GameObject eTransform = GameObject.Find("Enemy Spawn (1)");
            eTransform.transform.parent = null;
            Instantiate(Enemy[0], eTransform.transform.position, eTransform.transform.rotation);
            break;
    }

Now this code doesn't work the way I intended, see I have these gameObjects called "Spawn1~6" and they're all hidden, when the function is called it checks for the correct one, unhides it, then checks for the transform, i was just using "GameObject.Find" and I could not understand why but for some reason this code duplicated the eTransform. even when commenting out the instantiate line, and to make it worse, when it did instantiate the object, it would be the same rotation as the cube, and at the same position. So I tried to see if there was a better method to find the child.

https://docs.unity3d.com/6000.4/Documentation/ScriptReference/Transform.Find.html

This Is the API for Transform.Find, which was exactly what I was looking for. Finds a Child object inside a gameobject.

changing just this line helped, I also opted to not make a GameObject, but instead a Transform as that made more sense.

    switch (value) 
    { 
        case 0:
            Debug.Log("level " + value + " Chosen");
            Spawn1.SetActive(true);
            Transform eTransform = Spawn1.transform.Find("Enemy Spawn (1)");
            eTransform.transform.parent = null;
            Instantiate(Enemy[0], eTransform.transform.position, eTransform.transform.rotation);
            break;
    }

Now this works, but it still rotates the object incorrectly, I don't innately need the object to face any particular direction, so I opt to just resetting its rotation entirely to 0, 0, 0. I thought this would be a simple 

    eTransform.transform.rotation = new Vector3(0, 0, 0);

but because Quaternions suck and are confusing, this didn't work, so I looked up the correct line:





<img width="1540" height="891" alt="image" src="https://github.com/user-attachments/assets/5f273bb9-6d46-43c5-b608-7577d3aa5c30" />





This mostly worked, just had to slightly tweak it to:

    eTransform.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));

God some of the syntax here sucks. Anyway After that was done. we had one final problem, it was spawning in the floor, so simply needed to raise the transform.position to the height of the character, annoyingly the line is longer than I want it to be but awh well

    eTransform.transform.position = new Vector3(eTransform.position.x, 1.5f, eTransform.positon.z);

And with that, now I just need to repeat it for multiple enemies, and multiple level variants.

As I start to make the rest, I do wish I knew how scriptable objects worked better, as they intimdate me alot, but I imagine would work much better here as I am having to hard code so many more lines which is not only bad practice, but hard to read, and takes alot of time.

Anyway, as I am choosing to not waste my time doing this, I instead will focus on cleaning up the last aspects of the component.

Clearing the field on a button press, then making the dice reset.

My idea here, is I want to get rid of all instantiated objects, but I want to be able to do it through a button, that runs in another function, so I'm not sure I can just destroy the instantiated object, as this function wont have a reference to it. Instead I plan to create a "Child Clear" Empty, and once the button is pressed, it deletes all children, and I will have the enemies set themselves as children of this object.

So this code works... sort of. I needed to create an object, this object I was able to assign to the parent with this line of code I found on the api: https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/transform/setparent

    eTransform10.SetParent(childClear.transform, false);

The false simply means it will not inherit the position of the parent, which is might handy.

Then I made a new function as stated, and made a "foreach" loop, that just looks at each GameObject inside "Child Clear" (which we defined in the editor) and deletes them.

    public void DiceClear()
    {
        foreach (Transform child in childClear.transform)
        {
            GameObject.Destroy(child.gameObject);
        }
    }

I then made a new button and set this function is executed on it...

the issue I am having is I am not actually destroying the new GameObjects, instead the gameobject I created to determine where they are to go... I need to destroy the instantiated objects themselves... and I am not entirely sure how to grab that.

So it turns out the first thing i tried worked to grab them, simply on the line where I instantiate them, add "GameObject enemy 1 =" and that sorts it.

Unfortunately the objects are now spawning below the map, which is beyond me because I have them set to NOT take the transform from the childClear, but its the only change so it HAS to be what is changing it.

It turns out it was because I made a mistake, i thought the "false" in the SetParent made it stay where it was, it is literally the exact opposite, true keeps it current position, false moves it to the parent by its own axis. good to know.

On the bright side, the clear button works perfectly, no issues and they are all removed from the scene.

Last hurdle to get over Is I do also have to destroy the eTransform as once they exist in the scene I cannot reuse them without doing so.

Okay after testing that is not technically true. What was actually happening is that my script searches for "Enemy Transform (1~4)" inside a specific object, "Spawn1". then in the function I deParent it so I can make sure the instantiated object doesn't spawn based on its position. I forgot how my own code works temporarily and assumed I was generating these transforms, but I am not, so by deleting them unity doesn't know where to put the enemies. I instead need to reparent the transforms AFTER I deparent and set the transforms of the instantiated object.

With that, I finish up the MESS that is the amount of code this is. I am aware it is entirely too much, and there isn't much I know how to do to fix it...

Here it is below:

     public void DicePress(int value)
     {
         switch (value)
         {
             case 0:
                 Debug.Log("level " + value + " Chosen");
    
                 Spawn1.SetActive(true);
    
                 //Enemy 1
                 Transform eTransform10 = Spawn1.transform.Find("Enemy Spawn (1)");
                 eTransform10.transform.parent = null; //De-Parent so you don't spawn at dice 
                 eTransform10.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0)); // Reset Transform so you don't spawn tilted
                 eTransform10.transform.position = new Vector3(eTransform10.position.x, 1.5f, eTransform10.position.z); // Set you to be ground height
                 GameObject enemy01 = Instantiate(Enemy[0], eTransform10.transform.position, eTransform10.transform.rotation); // instantiate the correct corrosponding object and set it as a seperate gameobject
                 enemy01.transform.SetParent(childClear.transform, true); // set the parent to be ChildClear for later clearing
                 eTransform10.transform.SetParent(Spawn1.transform, true); //Reset the eTransform parent back to Spawn1 so you can reuse it
    
                 Transform eTransform20 = Spawn1.transform.Find("Enemy Spawn (2)");
                 eTransform20.transform.parent = null;
                 eTransform20.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform20.transform.position = new Vector3(eTransform20.position.x, 1.5f, eTransform20.position.z);
                 GameObject enemy02 = Instantiate(Enemy[0], eTransform20.transform.position, eTransform20.transform.rotation);
                 enemy02.transform.SetParent(childClear.transform, true);
                 eTransform20.transform.SetParent(Spawn1.transform, true);
    
                 //Enemy 3
                 Transform eTransform30 = Spawn1.transform.Find("Enemy Spawn (3)");
                 eTransform30.transform.parent = null;
                 eTransform30.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform30.transform.position = new Vector3(eTransform30.position.x, 1.5f, eTransform30.position.z);
                 GameObject enemy03 = Instantiate(Enemy[1], eTransform30.transform.position, eTransform30.transform.rotation);
                 enemy03.transform.SetParent(childClear.transform, true);
                 eTransform30.transform.SetParent(Spawn1.transform, true);
    
                 //Enemy 4
                 Transform eTransform40 = Spawn1.transform.Find("Enemy Spawn (4)");
                 eTransform40.transform.parent = null;
                 eTransform40.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform40.transform.position = new Vector3(eTransform40.position.x, 1.5f, eTransform40.position.z);
                 GameObject enemy04 = Instantiate(Enemy[2], eTransform40.transform.position, eTransform40.transform.rotation);
                 enemy04.transform.SetParent(childClear.transform, true);
                 eTransform40.transform.SetParent(Spawn1.transform, true);
    
                 break;
             case 1:
                 Debug.Log("level " + value + " Chosen");
    
                 Spawn2.SetActive(true);
    
                 //Enemy 1
                 Transform eTransform11 = Spawn2.transform.Find("Enemy Spawn (1)");
                 eTransform11.transform.parent = null;
                 eTransform11.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform11.transform.position = new Vector3(eTransform11.position.x, 1.5f, eTransform11.position.z);
                 GameObject enemy05 = Instantiate(Enemy[1], eTransform11.transform.position, eTransform11.transform.rotation);
                 enemy05.transform.SetParent(childClear.transform, true);
                 eTransform11.transform.SetParent(Spawn2.transform, true);
    
                 //Enemy 2
                 Transform eTransform21 = Spawn2.transform.Find("Enemy Spawn (2)");
                 eTransform21.transform.parent = null;
                 eTransform21.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform21.transform.position = new Vector3(eTransform21.position.x, 1.5f, eTransform21.position.z);
                 GameObject enemy06 = Instantiate(Enemy[0], eTransform21.transform.position, eTransform21.transform.rotation);
                 enemy06.transform.SetParent(childClear.transform, true);
                 eTransform21.transform.SetParent(Spawn2.transform, true);
    
                 //Enemy 3
                 Transform eTransform31 = Spawn2.transform.Find("Enemy Spawn (3)");
                 eTransform31.transform.parent = null;
                 eTransform31.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform31.transform.position = new Vector3(eTransform31.position.x, 1.5f, eTransform31.position.z);
                 GameObject enemy07 = Instantiate(Enemy[1], eTransform31.transform.position, eTransform31.transform.rotation);
                 enemy07.transform.SetParent(childClear.transform, true);
                 eTransform31.transform.SetParent(Spawn2.transform, true);
    
                 break;
             case 2:
                 Debug.Log("level " + value + " Chosen");
    
                 Spawn3.SetActive(true);
    
                 //Enemy 1
                 Transform eTransform12 = Spawn3.transform.Find("Enemy Spawn (1)");
                 eTransform12.transform.parent = null;
                 eTransform12.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform12.transform.position = new Vector3(eTransform12.position.x, 1.5f, eTransform12.position.z);
                 GameObject enemy08 = Instantiate(Enemy[0], eTransform12.transform.position, eTransform12.transform.rotation);
                 enemy08.transform.SetParent(childClear.transform, true);
                 eTransform12.transform.SetParent(Spawn3.transform, true);
    
                 //Enemy 2
                 Transform eTransform22 = Spawn3.transform.Find("Enemy Spawn (2)");
                 eTransform22.transform.parent = null;
                 eTransform22.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform22.transform.position = new Vector3(eTransform22.position.x, 1.5f, eTransform22.position.z);
                 GameObject enemy09 = Instantiate(Enemy[1], eTransform22.transform.position, eTransform22.transform.rotation);
                 enemy09.transform.SetParent(childClear.transform, true);
                 eTransform22.transform.SetParent(Spawn3.transform, true);
    
                 //Enemy 3
                 Transform eTransform32 = Spawn3.transform.Find("Enemy Spawn (3)");
                 eTransform32.transform.parent = null;
                 eTransform32.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform32.transform.position = new Vector3(eTransform32.position.x, 1.5f, eTransform32.position.z);
                 GameObject enemy10 = Instantiate(Enemy[1], eTransform32.transform.position, eTransform32.transform.rotation);
                 enemy10.transform.SetParent(childClear.transform, true);
                 eTransform32.transform.SetParent(Spawn3.transform, true);
    
                 //Enemy 4
                 Transform eTransform42 = Spawn3.transform.Find("Enemy Spawn (4)");
                 eTransform42.transform.parent = null;
                 eTransform42.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform42.transform.position = new Vector3(eTransform42.position.x, 1.5f, eTransform42.position.z);
                 GameObject enemy11 = Instantiate(Enemy[0], eTransform42.transform.position, eTransform42.transform.rotation);
                 enemy11.transform.SetParent(childClear.transform, true);
                 eTransform42.transform.SetParent(Spawn3.transform, true);
    
                 break;
             case 3:
                 Debug.Log("level " + value + " Chosen");
    
                 Spawn4.SetActive(true);
    
                 //Enemy 1
                 Transform eTransform13 = Spawn4.transform.Find("Enemy Spawn (1)");
                 eTransform13.transform.parent = null;
                 eTransform13.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform13.transform.position = new Vector3(eTransform13.position.x, 1.5f, eTransform13.position.z);
                 GameObject enemy12 = Instantiate(Enemy[2], eTransform13.transform.position, eTransform13.transform.rotation);
                 enemy12.transform.SetParent(childClear.transform, true);
                 eTransform13.transform.SetParent(Spawn4.transform, true);
    
                 //Enemy 2
                 Transform eTransform23 = Spawn4.transform.Find("Enemy Spawn (2)");
                 eTransform23.transform.parent = null;
                 eTransform23.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform23.transform.position = new Vector3(eTransform23.position.x, 1.5f, eTransform23.position.z);
                 GameObject enemy13 = Instantiate(Enemy[2], eTransform23.transform.position, eTransform23.transform.rotation);
                 enemy13.transform.SetParent(childClear.transform, true);
                 eTransform23.transform.SetParent(Spawn4.transform, true);
    
                 break;
             case 4:
                 Debug.Log("level " + value + " Chosen");
    
                 Spawn5.SetActive(true);
    
                 //Enemy 1
                 Transform eTransform14 = Spawn5.transform.Find("Enemy Spawn (1)");
                 eTransform14.transform.parent = null;
                 eTransform14.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform14.transform.position = new Vector3(eTransform14.position.x, 1.5f, eTransform14.position.z);
                 GameObject enemy14 = Instantiate(Enemy[0], eTransform14.transform.position, eTransform14.transform.rotation);
                 enemy14.transform.SetParent(childClear.transform, true);
                 eTransform14.transform.SetParent(Spawn5.transform, true);
    
    
                 //Enemy 2
                 Transform eTransform24 = Spawn5.transform.Find("Enemy Spawn (2)");
                 eTransform24.transform.parent = null;
                 eTransform24.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform24.transform.position = new Vector3(eTransform24.position.x, 1.5f, eTransform24.position.z);
                 GameObject enemy15 = Instantiate(Enemy[2], eTransform24.transform.position, eTransform24.transform.rotation);
                 enemy15.transform.SetParent(childClear.transform, true);
                 eTransform24.transform.SetParent(Spawn5.transform, true);
    
    
                 break;
             case 5:
                 Debug.Log("level " + value + " Chosen");
    
                 Spawn6.SetActive(true);
    
                 //Enemy 1
                 Transform eTransform15 = Spawn6.transform.Find("Enemy Spawn (1)");
                 eTransform15.transform.parent = null;
                 eTransform15.transform.rotation = Quaternion.Euler(new Vector3(0, 0, 0));
                 eTransform15.transform.position = new Vector3(eTransform15.position.x, 1.5f, eTransform15.position.z);
                 GameObject enemy16 = Instantiate(Enemy[2], eTransform15.transform.position, eTransform15.transform.rotation);
                 enemy16.transform.SetParent(childClear.transform, true);
                 eTransform15.transform.SetParent(Spawn6.transform, true);
    
                 break;
         }
     }
     
I am now working on my final component, putting them all together.

Most of this is smooth sailing, as I have to just move code from one project to another. One thing I have done though, is make some small improvements, I intended to do earlier, for example, I am making the firing work properly, decreasing overtime, instead of just on click. 

This has lead to a number of issues, currently, I believe the issue to be within the unity input system, but before I get to that, I will show off my code:

Currently, if you shoot, it starts a coroutine depending on which button you press, both are almost identical so I'll show the burst one:

    private IEnumerator BurstFire()
    {
        if (burstReload) // Simple loop that just increases ammo until it gets to max ammo
        {
            Debug.Log("Shooting");
            for (int i = 0; i < maxAmmoType2; i++)
            ammoType2++;
            yield return new WaitForSeconds(burstReloadSpeed);
        }
        if (ammoType2 >= maxAmmoType2) // Extra step to make sure ammo never goes over max
        {
            ammoType2 = maxAmmoType2;
            burstReload = !burstReload;
        }
        else
        {
            ammoType2--;
            yield return new WaitForSeconds(burstFireTiming);
            ammoType2--;
            yield return new WaitForSeconds(burstFireTiming);
            ammoType2--;
        }
    }

Firstly, I am really proving myself with the new skills I am picking up, which is incredibly satisfying. I was terrified of loops before and know I can use them consistently without assistance. Anyway the point of this loop is to streamline all of the weapon stuff to one area, this also gets called when the player needs to reload.

The loop itself just increments your ammo until you are at max. using the WaitForSeconds as a guide on how long to pause between increments.

Currently I am having an issue with this not being called, now I am intending to have this happen continously

Turns out it was the Equals sign, it states "If the player is at max ammo, set their ammo to max" which is always the case on start of scene.

removing this fixed it.

Next Issue I am facing is trying to make it work whilst holding the button, which is a little bit of a pain. Idea 1 was simply, add the hold interaction, learn how it works... it didn't work. Essentially the way I think the interaction works is it checks how long the button has been held down, and if that matches a time set in the Input Actions, then it runs the function, if is let go before then, it doesn't run anything. Which is fair, if not a little misleading.

Moving forward my next idea was to kind of stitch together what I already have. as the mouse moving is a continuous input, same with WASD. So surely holding can continuously apply something. the way movement works is all code is in update, so that wont work for me. BUT the technique used by camera movement on the mouse looks promising. it uses this line:

    LookAction = ctx.ReadValue<Vector3>();

And applies it in Fixed Update, so, why don't I try the same thing with this line

    shootFloat = ctx.ReadValue<Vector3>();

This isn't allowed because it can't convert a float to a Vector3. This is annoying and the thing is I did find a work around, but ultimately it was pointless, as you can't use this type of input on a button press like mouse0. If you were curious though this was my work around.

    shootVector3 = ctx.ReadValue<Vector3>();

    void FixedUpdate()
    {
        if(shootVector3 == new Vector3(0, 0, 0));
    }

Regardless being told its the input type gave me ANOTHER Idea, using the .started call instead of performed, below is what my code looks like for the Shooting input:

    void OnEnable()
    {
        playerController.Player.Shoot.performed += OnShoot;
        playerController.Player.Shoot.canceled += OnShoot;
    }

    void OnDisable()
    {
        playerController.Player.Shoot.performed -= OnShoot;
        playerController.player.Shoot.canceled -= OnShoot;
    }

What I want to do is minimise it to:

    void OnEnable()
    {
        playerController.Player.Shoot.started += OnShoot;
    }
    
    void OnDisable()
    {
        playerController.Player.Shoot.canceled -= OnShoot;
    }

This didn't work.. only other Idea I have is making a while loop that runs whilst the ctx.started is true, but to be honest I am not sure if that will work, because surely the function should be running endlessly as is?

This is my function, and while apparently cannot be used in this context... not sure why.

    void OnShoot(InputAction.CallbackContext ctx)
    {
        if (weaponSelectInt == 0 && while(ctx.started))
        {
            StartCoroutine(RapidShot());
        }
    
        if (weaponSelectInt == 1)
        {
            StartCoroutine(BurstFire());
        }
    }

Oh I am an idiot, it can't be used in an if statement, just moving the loop out and placing the statements inside no longer provides an error.

So I ran it... and my unity seems to have crashed... it's not even doing the not responding thing it's just straight up nothing... That's great.

I think the issue is that it wasn't a "Do While" loop, that a quick google told me I needed to use instead.

After testing this, it crashed again and I instead got assistance from the teacher David.

Essentially we needed to create a variable that detected the context for if we were shooting. then create a boolean for if we were holding the key down, then run the coroutine, run all of the lines that need to be repeated as loops and finally add the conditions that the corrosponding booleans are true or false depending on context.


    void OnShoot(InputAction.CallbackContext ctx)
    {
        if(shooting = ctx.ReadValue<float>() > 0)
        {
            holding = true;
            StartCoroutine(RapidShot());
        }
        else
        {
            holding = false;
            StopCoroutine(RapidShot());
        }
    }

    private IEnumerator RapidShot() // Copy these to the burst version.
    {
        shootIsRunning = true;
        if (!rapidReload && ammoType1 > 0 && shootIsRunning == true) // Shooting Rapidly itself
        {
            for (int i = ammoType1; i > 0; i--)
            {
                Debug.Log("Shooting");
                ammoType1--;
                if (holding == false)
                {
                    yield break;
                }
                yield return new WaitForSeconds(rapidFireSpeed);
            }
        }
    
        if (rapidReload && shootIsRunning == true) // Simple loop that just increases ammo until it gets to max ammo
        {
            for (int i = ammoType1; i < maxAmmoType1; i++)
            {
                ammoType1++;
                yield return new WaitForSeconds(rapidFireReloadTime);
            }
            rapidReload = !rapidReload;
            shootIsRunning = false;
        }
    }

After A bit of editing to both the BurstFire Coroutine and the RapidFire Coroutine, I now have completed the weapons entirely with the help of david, (I may add enemy damage through a raycast later, but I will see.) 

Here is how they work

    private IEnumerator RapidShot() // Ebony
    {
        shootIsRunning = true;
        if (!rapidReload && ammoType1 > 0 && shootIsRunning == true) // Shooting Rapidly itself
        {
            for (int i = ammoType1; i > 0; i--) // Loop Added to shoot until out of ammo.
            {
                Debug.Log("Shooting");
                ammoType1--;
                if (holding == false)
                {
                    yield break;
                }
                yield return new WaitForSeconds(rapidFireSpeed);
                shootIsRunning = false;
            }
        }
    
        if (rapidReload && shootIsRunning == true) // Simple loop that just increases ammo until it gets to max ammo
        {
            for (int i = ammoType1; i < maxAmmoType1; i++)
            {
                ammoType1++;
                yield return new WaitForSeconds(rapidFireReloadTime);
            }
            rapidReload = !rapidReload;
            shootIsRunning = false;
        }
    }

Firstly we have a boolean called "shootIsRunning" This is part of the steps taken to stop this coroutine running too many times. We have two if statements, 1 is checking, if you are ready to reload, if you're ammo count is above 1, and if the previous variable is true. If all that is true, it runs a loop, this creates an int, matches it to your ammo, and runs the code until it reaches 0. The code itself decrements your ammo, checks if you're still holding, if you are, stop the coroutine. IF you are not, wait the fire rate of the weapon, then set shootIsRunningFalse, shootIsRunning is set to false to stop other instances of the coroutine also shooting if created, whilst the loop is still runnning. 

Next if Statement is for reloading, this simply checks if you are ready to reload, and the previous bool is true, if so another loop is created, it also creates an int, sets it to ammoType, loops until it is equal to maxAmmoType. Inside it's simply add 1 ammo, then wait the reload timing. Outside the loop Rapid reload is set to false, and shootIsRunning is also set false.

This was what I worked on with david, making some small changes myself, like the reload loop. Some variables are required outside the funtion such as: 

     void OnShoot(InputAction.CallbackContext ctx)
     {
         if(shooting = ctx.ReadValue<float>() > 0 && !shootIsRunning && weaponSelectInt == 0 && ctx.started)
         {
             holding = true;
             StartCoroutine(RapidShot());
         }
    
         if(shooting = ctx.ReadValue<float>() == 0 && weaponSelectInt == 0)
         {
             holding = false;
             StopCoroutine(RapidShot());
         }
    }

if the correct weapon is selected, shootIsRunning is not currently you are holding down the mouse button (Which is told by the line "shooting = ctx.ReadValue<float>() > 0) and you have used the "started" call, then it sets the holding bool true, and runs the coroutine.

furthermore if the mouse is let go, under similar conditions, then set holding false, and stop the coroutine.

additionally to check if the reload bool needs to be true or not, this is ran in FixedUpdate:

    if (ammoType1 < 1 && holding == false)
    {
        rapidReload = true;
    }

Now alone I worked on making this function for the Burst Fire.

    private IEnumerator BurstFire() // Ivory
    {
        shootIsRunning = true;
        if (!burstReload && ammoType2 > 0 && shootIsRunning == true) // Shooting Rapidly itself
        {
            Debug.Log("Shooting");
            ammoType2--;
            yield return new WaitForSeconds(burstFireShotTiming);
            ammoType2--;
            yield return new WaitForSeconds(burstFireShotTiming);
            ammoType2--;
            yield return new WaitForSeconds(burstFireBurstTiming);
            if (holding == true)
            {
                StartCoroutine(BurstFire());
            }
            else
            {
                shootIsRunning = false;
            }
        }
    
        if (burstReload && shootIsRunning == true) // Simple loop that just increases ammo until it gets to max ammo
        {
            while (ammoType2 != maxAmmoType2)
            {
                ammoType2++;
                yield return new WaitForSeconds(burstReloadPause);
                ammoType2++;
                yield return new WaitForSeconds(burstReloadPause);
                ammoType2++;
                yield return new WaitForSeconds(burstReloadSpeed);
            }
    
            burstReload = !burstReload;
            shootIsRunning = false;
        }
    }

Only major differences are the shooting statement checks if you on the adjacent ammoType. It no longer requires a loop, as it being in one was causing a bug where once you clicked, it ran continuously (If I wanted to add an accessibility option, I could add the loop back, if the mouse is double clicked, and then it will empty mag, only breaking if clicked again). I needed to make it so that the coroutine was called again from inside itself if you are holding the button, because I didn't the "shootIsRunning" bool would be set to false, and you haven't initiated the coroutine again so it doesn't know to set it to true to continue firing. A simple if statement fixed this. Finally Reloading uses a while loop instead of a for loop, because when I used a for loop it counted up the amount of times that maxammo2 was set to, not until the two values where equal, causing the ammo to overflow under many circumstances, this way it will always refill to the value set by maxammo2. beyond that I just wait for the correct timings that I set in the inspector with variables like "burstReloadPause" or "burstReloadSpeed"

## 12/12/26 ##

Moving On I realised my movement script might as well have been in a 2D scene because functionally it only works in 2D, so after doing some research on how to implement movement in the new Input System 3D, I saw some arguments that using strict Rigidbody Movement was not reccomended, and instead I should use a character controller, as it is not a skill I have, I opted to do just this.

To do so I am using this tutorial: https://www.youtube.com/watch?v=v_ncMFEoHTg

Below I will explain the code, how it works, and what I changed to fit my project.

Before I explain the code, I want to explain a lot of what I will be writing may seem like I am directly copying the video, but I assure you I am intentionally rephrasing his words to a language I understand to prove I am not just using their code but learning from it as well.

Firstly I already have a camera script set up so I ignored all details that had to do with the camera in the video.

Immediately into the scripting part of the video I have a change, that being the "moveVector" part, firstly, I am not entirely sure how the video access this variable outside of this script, I will ahve to ask how this is possible, but regardless, it is using a different method to grabbing the new input system than I, so I just replace the  line "moveInput = InputSystem.actions.FindAction("move");" with "playerController.Player.Move.perfomed += OnMove;" and I change the part of the line in update that says "moveInput.readValue<Vector2>();" to "playerController.Player.Move.ReadValue<Vector2>();"

So to quickly preface, I am pausing essentially line by line of this video to make sure I understand and document effectively, the video just explained you can move a local variable to another function if when you call it you "pass through" said variable, which just means adding it in the brackets of the call... I think. Oh and accepting it in the brackets of the function too... I think.

    void Update()
    {
        Vector2 moveVector = playerController.Player.Move.ReadValue<Vector2>();

        HandleMovement(moveVector)
    }

    private void HandleMovement(Vector 2 moveVector)
    {

    }

Next I am making 2 vector2's so I can define what is forward and right, as well as what is our old Vertical movement in a new float called "oldY". Then we calculate our NEW speed with "Vector2 newSpeed" Apparently the move vector uses x for both left and right movement, and then y for both forward and backwards movement, so no need for more than those 2 as we can swap when necessary.

Then we set the moveDirection to the two "forward" & "right" vectors we made, multiplying them by the two axis of "newSpeed", and setting our y afterwards to "oldY".

Lastly, we plug in the moveDirection to the characterController to move the character with this line:

    charControl.Move(moveDirection * Time.deltaTime);

Next up is jumping!

So we create a new Input, define it blah blah, obviously similar change to the movement where I used my formatting of OnEnable as apposed to InputAction =.
Then he creates a new bool: jumped. This is so we can only jump when grounded. In OnJump we set it to true, and in update we run an if statment:

// By the way, quick note that my variable name for the character controller is "charControl"

    if (!charControl.isGrounded)
    {
        jumped = false;
    }

Next in the move function we make it so the moveDirection accounts for our jumpForce IF we are jumping, if not it stays as oldY. In the video he creates an alternate shorter line, but I do not understand what the syntax means, so I will not be using it

Original Line:

    if (jumped && charControl.isGrounded)
    {
        moveDirection.y = jumpForce;
    }
    else
    {
        moveDirection.y = oldY;
    }

Shorter Line:

    moveDirection.y = (jumped && charControl.isGrounded) ? jumpForce : oldY;

I would like to have a guess, as a couple days ago when Samuel White assisted with the fourth component. I asked what this "?" meant in programming context, and I am pretty sure what he said was if the computer runs into that line and doesn't understand it, it would not freak out and run an error, instead doing whatever else you tell it. 
This makes me think the way this line works is it defines the condition first, and adds the ? after, it defines moveDirection.y as jumpForce, and then if it can't run the condition, it instead defines it as whatever is on the other side of : which is oldY. 

The reason I say I don't understand it is, I am not entirely sure of what the colon means, I am guessing in this context it is something to jump to if necessary...? I don't know. And as I am unsure I will air on the side of caution and instead use the line I understand.

The final part of jumping is simply adding gravity.

    if (!charControl.isGrounded)
    {
        moveDirection.y -= Gravity * Time.deltaTime;
    }

Pretty simple, not much to comment on, although I have noticed this guys camelCasing is not what we are taught, so in most cases I correct it, but in this case with "Gravity" I see it as fundamental enough that I do not mind leaving it capitalised, as I will not ever be mixing up this variable name with something else (Although arguably this is not a good excuse, as I should just universally use the camel casing, here I just thought it looked nice.)

Next is a Sprint, whilst It is not necessary for my game, I think it is a nice addition, and something I could benefit from learning.

the only thing you need for this apparently is a single line in Update():

    currentMoveSpeed = runInput.IsPressed() ? runningSpeed : WalkSpeed;

Now this is unfortunately using the same thing as before, but he doesn't offer an alternative, and as I am unsure on the "IsPressed()" call as well, I am going to implement this line anyway.

Okay so instead of just implementing it I got an itch to try and understand it, and according to the internet, these two sources specifically:

https://stackoverflow.com/questions/17034475/in-c-sharp-what-category-does-the-colon-fall-into-and-what-does-it-really
- And then Looking into Ternary Expressions
https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator

I can put together that it is like a formatting tool, the same way that right now I am not entirely sure why sometimes we use () instead of {} instead of [] instead of <> and so fourth. Colons are used to let the computer know that if there is a colon on the other side, do the correct thing in this context from a list of options... I think.

I then quickly checked the documentation for the "isPressed()" line and found this:

https://docs.unity3d.com/Packages/com.unity.inputsystem@1.4/manual/Actions.html

(ctrl + f "isPressed() to jump to the line I found)

It says isPressed essentially just checks the state of a button for what context you are currently in, the example it gave was in an if statement, which is funny because that means that the big struggle I have been having with the new input system could have been avoided.

See in component 1 I mentioned I have been crippled by the new input system as it has made all of the time I have been learning unity's old inputs system useless as all of the syntax has changed, and whilst that is technically true, this let's me know I could have been doing essentially the same thing as before. Let me show you what I mean:

I used to write lines like this:

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            rb.AddForce(jumpForce * Time.deltaTime)
        }
    }

And I thought that wouldn't work in the new input system... But this code would:

    void Update()
    {
        if (playerController.Player.Jump.IsPressed())
        {
            rb.AddForce(jumpForce * Time.deltaTime)
        }
    }

Now of course the new Input System is much better, I am sure my old code was inefficient and needed improvement, but like I said, I felt CRIPPLED by the change, and struggled with understanding it until this very module, so it is funny that if I REALLY needed something this was there, I just didn't know.

Anyway
With that understood I go back to my code and replace the jump Line and add the Sprint one too.

Now I plan to watch the camera part of the video, as it may mean the player moves where they are looking, and not world forward, but before I did that, I wanted to check there were no mistakes. So I tried running this, and at first I got an error I expected, "Cannot read value of type "Vector2" from composite 'UnityEngine.System.Composites.vector3Composite'~" Now this made sense, I expected this as I did notice throughout the video he was using a Vector2, and I thought move value was already set to 3 by default, and as I skipped forward to the player set up & Scripting, I hadn't seen him assign his Input Actions yet. But the peculiar thing is that I went into the InputActions and assigned the Control Type of Move to Vector2, and still I cannot move...? It seems to still be hitting me with this same error? 

Okay, so it was simpler than I thought, essentially, when I set up the Input Actions, I made a Move action, and added a Vector3 Composite to it, and he did not, he added a Vector2 Composite, so when I changed the control type, it didn't matter because the actual key presses (or better explained as the group that contains the key presses) were marked as a vector3 Composite, changing THAT should work.

Hazzah it does, and it also does have the same issue I expected where we are moving forward of the object itself, not the camera, It seems I am going to have to take the parts of his code that fix this with the camera movement, and change it to apply to mine.

Okay... So he doesn't apply his looking movement to the camera, he applies it directly to the player object, which makes this a slight bit more difficult, it means I essentially have to do it myself, but that's fine because I already have a theory on how:

- Essentially take the orientation transform I grabbed earlier and set that to direction.forward & direction.right somehow

First Idea to do this is edit the local variables of forward and right, and add orientation to their definitions
From: 

    Vector3 forward = transform.TransformDirection(Vector3.forward);
    Vector3 right = transform.TransformDirection(Vector3.right);

To:

    Vector3 forward = orientation.transform.TransformDirection(Vector3.forward);
    Vector3 right = orientation.transform.TransformDirection(Vector3.right);

This literally worked first try...
Like no issues, nothing I could see when running anyway... I am shocked, if something comes up in further testing I will document it and continue to try to apply this idea, but honestly I am shocked it worked... immediately.

A separate issue has come of this, clearly the camera does not like that it is CONSTANTLY being updated, I can see it's position always being set. This is causing an after effect on objects. I am not sure what I can do to fix this especially as the lines for camera movement aren't exactly my own they are from Johnny Burkett who helped with component 2, as whilst camera movement wasn't necessary, I imagined It would help alot.

Firstly, I spoke to Johnny over the phone and mentioned the issue, and when describing it I used this example "When you have a float say in update, over Time.deltaTime, then you try to cap that float by writing if float > x, float = x; you can see the float jumping up and then down, that is happening but with the camera, I can see it constantly being teleported where it needs to be" and this made me realise, the camera is not a child of the player, instead it is a child of a empty game object called "Camera Holder" which itself has a script called "Camera Holder" (believe it or not) and the only line in there is 

    transform.position = camPos.transform.position;

camPos is just another empty that states where the cam SHOULD be at all times.

So if I just place the cam in the same position and un-child it from the camera holder, and add it as a child of player, then surely it should work. 

...It didn't work.

So I took to google, and I just explained my problem. I typed "unity my camera feels like it lags behind when moving and looking"

And I personally have a disdain towards AI so usually I type -AI after searches but I forgot to and when the result popped up I remembered what andy said about using it as a tool to learn from, so I decided to look to see what it's fix was.

it suggested a couple things, making sure to check the code is in the right update function, checking on Rigidbody Interpolation, checking damping and smoothing on my camera. None of those seemed to me like my issue, but one option seemed like it could help "Keep movement loops consistent: Avoid mixing Update() and FixedUpdate() movement on the same moving body" which made me realise all of my movement code is in update, and all of my camera code is in FixedUpdate.

I tried moving it and it's... a bit better, before it felt like the camera was catching up far too late as it was in fixed update and movement was in update, so having them in the same seems to be halfway to what I want, perhaps listening to the first thing it says with "Move Camera code to LateUpdate()" may work instead.

To be honest... It doesn't really feel better in LateUpdate. That is a shame, this is still very playable, but I would like a fix, I will research some more but as everything is *Functional* I will leave it if I have to.

So I tried messing around with things I don't understand...

Essentially I looked further in that google tab, looking to see if other people had this issue and alas they did! here is the thread:

https://discussions.unity.com/t/first-person-camera-add-lag-to-avoid-jerky-perception-on-movement/703357/6

What I took from this is people telling him to lerp, and to change a part of his code to make it so it can run this, now trying to apply this to my code is... difficult

Essentially he is clearly using the rigidbody to assist with turning, this isn't what I am doing so I have to try and patch work things to fit my scene.

The suggestion was this 

"Change this line: rb.MoveRotation(Quaternion.Slerp(rb.rotation, rb.rotation* Quaternion.Euler(newRotation), .4f); To this line: rb.MoveRotation(Quaternion.Lerp(rb.rotation, Quaternion.Euler(newRotation), .4f));"
But the problem is his definition for "newRotation" contains a variable I don't have, nor do I know what it means, that being "_yaw"

So I tried to make it fit in any way I could to see if something would work, that ended in this monstrosity

    private void LateUpdate()
    {
        float mouseX = LookAction.x * Time.deltaTime * sensX;
        float mouseY = LookAction.y * Time.deltaTime * sensY;
    
        yRotation += mouseX;
        xRotation -= mouseY;
        xRotation = Mathf.Clamp(xRotation, -90f, 90f);
        
        float yaw = 5f;
        Quaternion yawApplication = Quaternion.Euler(0f, yaw, 0f);
        Vector3 newRotation = new Vector3(xRotation, yRotation, 0f);
        cam.transform.rotation = Quaternion.Lerp(yawApplication, Quaternion.Euler(newRotation), 0.4f);
        orientation.rotation = Quaternion.Euler(0f, yRotation, 0f);
    
    }

Top part of that code is what was already there, but essentially wanted to run Lerp, but the first to variables have to be quaternions, so I couldn't simply have a random Vector3 like LookAction be that, I had to MAKE a Quaternion, and when I did it needed to apply things correctly, so I created a yaw float, set a random value as 5, then spent 2 minutes trying every combination of how to make a Quaternion variable until I got one that didn't throw me an error, then made a NEW local variable called newRotation, and then changed the cam.transform.rotation line from what it was to what it is, the idea being it lerps from yawApplication to newRotation by 0.4f, and this.... Made my character look drunk and could barely move correctly, although spending the time to document this did make me realise I mixed up the positions of yawApplication and new Rotation, so I am going to try and swap them, but to be entirely honest, I do not understand what exactly I am doing or if it will work, and if it does, I won't really understand why... God I hate Quaternions!

Yeah I mean, it still feels... Wrong, I am not even sure what yaw is, right now my best guess is that it tells the computer when to cut to the other side, because that is what's happening. Whenever I turn too far one direction, the camera snaps the other way, it is odd, I can try turning the yaw value higher but I doubt it will do anything, nor do I really want this code in my script.

Yeah I don't know, it doesn't look horrible, but I would like full 360 movement for my character so it is already a no, and also it like... doesn't work anyway, the thing I wanna fix is the jitter on all objects the camera can see. That still happens anyway, So I will be reverting back.

I have one other option, and that is to try whatever the video wanted to do. I kind of don't want to do this, as I have already taken all this other code from it and my looking works fine. but it is worth at least seeing if this bug persists there too.

The bug persists there too. I will be leaving this issue alone as I truly have no idea on how to fix it, nor enough care to commit to learning how to. It is probably a smoothing thing as I have seen smoothing in other camera scripts before and I don't have one here but I have tried too many options at this point. Also as a further note, for some weird reason, with the current camera movement, when I move the player and the camera on the y axis, it speeds up dramatically, I don't know why, and to be honest I don't care. 

Moving onwards

The guns all work, the camera works, the movement works, only thing left is the Abilities and Dice, so next is the Abilities.

Okay. I have been putting in the code for the abilities for a while now. Haven't run into many issues or changes, so not documented much since, but now I have found one, in one of my abilities scripts. One of my abilities is teleporting, and I would like to have it that you teleport a set distance in front of you, then have a delay, this is the code to make that happen:

    using System.Collections;
    using UnityEngine;
    
    public class TeleportAbility : Ability
    {
        private PlayerController pc;
        public float teleportDistance;
        public float teleportDelay;
    
        public override void TriggerAbility()
        {
            StartCoroutine(Teleport());
        }
    
        public IEnumerator Teleport()
        {
            transform.Translate(pc.transform.position.x + teleportDistance, pc.transform.position.y, pc.transform.position.z);
            yield return new WaitForSeconds(teleportDelay);
        }
    }

There is a slight change from the original code, which didn't use a coroutine as there was no delay in that one, but my current issue is that I do not know how to change the transform.Translate line to make it to encorporate orientation.forward.

It seems this line MAY work:

    transform.Translate(pc.orientation.forward * teleportDistance);

but the issue is that it doesn't make sure to only affect one axis. See when I tried to only change the first variable in the original line to this, and then keep the other two, it tells me it cannot convert a float to Vector3. 

AI told me it was only missing "Space.World".

## 13/12/26 ##

So I tried to run that fix last night, and at the same time just generally test the abilities as a whole, and my unity crashed... But see this was not a normal crash, unity just... stopped, forever. It was miserable, and I did not know why. I called friends over, a third year gave it a looked for several hours... Nothing, an alumni Gave it a look... nothing, I spent the enitrety of the rest of the night on it myself... Nothing. But then I woke up this morning and continued debugging.

Essentially to explain the issue I am going to run you through how my abilities work:

    public void ActivateDice(int value)
    {
        prefabValue = value;
        if (abilities.Length < value) return;
        currentAbility = abilities[value]; // Sets the ability to the corrosponding value in the abilities list
        Debug.Log($"Selected Ability {currentAbility.name}");
    }

This function checks a value (how it does that is not important right now), and sets a currentAbility to that value, then: 

    void OnUseAbility(InputAction.CallbackContext ctx)
    {
        if (!currentAbility) return;
        currentAbility.TriggerAbility();
    }

TriggerAbility() is a function in an Abstract Class that is referenced here. It is an abstract function which other scripts override with a function of the same name. 

This is one of the scripts overriding it:

    public class SpawnableAbility : Ability
    {
        private PlayerController pc;
    
        [Header("Ability Variables")]
        public GameObject[] spawnable;
        public float spawnDistance = 2f;
        public float spawnCap;
        public GameObject instantiatedObj;
    
        private void Awake()
        {
            if (!pc)
            {
                pc = FindFirstObjectByType<PlayerController>();
    
                if (!pc) Debug.LogError("Player Script 'pc' could not be found");
            }
        }
        public override void TriggerAbility()
        {
            Vector3 spawnPos = pc.orientation.position + pc.cam.transform.forward * spawnDistance;
    
            if (spawnCap == 0)
            {
                Instantiate(spawnable[pc.prefabValue], spawnPos, pc.orientation.rotation);
                spawnCap++;
            }
    
            if (spawnCap >= 1)
            {
                Destroy(instantiatedObj);
                spawnCap--;
                TriggerAbility();
            }
        }
    }

What was wrong here is I tried to call this function again on a condition. Now I am not entirely sure why, but speaking to some other alumni, apparently unity REALLY DOES NOT like when you do this, so it was running into the line and having a hissyfit. So instead I just repeated the code inside and it worked fine! I am so happy honestly, this caused so much stress, the single bug that caused the most time out of anything. 

Moving onwards.

The teleport doesn't seem to work properly, the character controller is my first guess, I am using Transform.Translate so I imagine the controller tries to override this and then it snaps back in place. This is something I will research to see if is true.

Quick google proves me correct, apparently the character controller has its own personal definition as to what "Position" is, and set's the players position to it every single frame, so any outside adjustments just get overwritten. I will admit I got this from what somebody said on a forum, not exactly a valid source of information.

So I plan on disabling the character controller temporarily in the function where I teleport, then immediately re-enabling it.

Okay. So the code works... as in the character teleports, but in the wrong direction, I immediately caught it is because it was transform.forward.x The x in this case is always one direction, so it is always moving there, I am unsure on how to change this though... as I need it to be a singular number so I can multiply it by a float.

After hitting my head against the wall for a bit, the answer was incredibly simple:

    trnasform.position += pc.orientation.transform.forward * teleportDistance;

That is it. I am shocked I didn't figure it out sooner. Many bugs could come of this in a real environment, but as I am not in a real environment, I do not have to worry about that.

Moving onwards, all abilities now work as intended, so this component is now fully implemented, finally moving onto the enemy spawns.

Starting off, I wanted to start learning scriptable objects. as my last method of doing this was so long and inefficient, I chose to try and rebuild to learn even further. So starting off I needed to understand scriptable objects. The first thing I did was go to the Unity API, and I found this:

https://docs.unity3d.com/6000.1/Documentation/Manual/class-ScriptableObject.html

now this was INCREDIBLY convenient, as I am making a spawning system, so the api using these in similar ways saved me here, I loved this!

I will do line by line what the api did, explaining it, then showcasing what I changed, and it was alot.

Firstly it created a Scriptable object script, and added some values in there such as a name, spawn points as an array and numberOfPrefabsToCreate. these all are values that can be changed depending on the scriptable object, which is incredibly useful information to have!

then it created a spawning monobehaviour script, and attached it to the player, this script uses the scriptable objects and tells them what to do.

Below is the code from that spawner script:

    using UnityEngine;
    
    public class Spawner : MonoBehaviour
    {
        // The GameObject to instantiate.
        public GameObject entityToSpawn;
    
        // An instance of the ScriptableObject defined above.
        public SpawnManagerScriptableObject spawnManagerValues;
    
        // This will be appended to the name of the created entities and increment when each is created.
        int instanceNumber = 1;
    
        void Start()
        {
            SpawnEntities();
        }
    
        void SpawnEntities()
        {
            int currentSpawnPointIndex = 0;
    
            for (int i = 0; i < spawnManagerValues.numberOfPrefabsToCreate; i++)
            {
                // Creates an instance of the prefab at the current spawn point.
                GameObject currentEntity = Instantiate(entityToSpawn, spawnManagerValues.spawnPoints[currentSpawnPointIndex], Quaternion.identity);
    
                // Sets the name of the instantiated entity to be the string defined in the ScriptableObject and then appends it with a unique number. 
                currentEntity.name = spawnManagerValues.prefabName + instanceNumber;
    
                // Moves to the next spawn point index. If it goes out of range, it wraps back to the start.
                currentSpawnPointIndex = (currentSpawnPointIndex + 1) % spawnManagerValues.spawnPoints.Length;
    
                instanceNumber++;
            }
        }
    }

Starting off they make some basic variables, a reference to the scriptable object, and run the function in start. 
Following this it made a local variable inside the function, to be entirely honest, this, as well as the line that expands on this, are what I am weakest on.

Moving forward it creates a loop that runs until "i" is equal to the number of prefabs necessary. Pretty simple stuff.
it creates a GameObject and instantiates off of it. it sets the gameobject that it will be instantiated as, as whatever is assigned in the inspector. It then finds a spawn point that is in the scriptable object, and is followed by "Quaternion.Identity". I don't exactly know what that does, but I think it means just set the rotation to whatever it is by default, which would be 0, 0, 0.

Then on the next line it sets its name to be whatever the scriptable object thinks the name should be, and gives it an instance number besides it.

finally it moves to the next spawnpoint in the list, and there is none, it goes back to the start. I understand That THAT is what happens, but I am not entirely sure how the syntax of the line works.
Also it increments the instance number so no repeated names are made!

Perfect, now we understand how Unity did it, let's run through what I applied! (unfortunately, I cannot showcase errors ran into, as I was working straight for a while, and documenting would have thrown me off and made learning a lot more difficult).

My Scriptable Object Code Below: 

    using UnityEngine;
    
    [CreateAssetMenu(fileName = "LevelSelect", menuName = "Scriptable Objects/LevelSelect")]
    public class LevelSelect : ScriptableObject
    {
        [Header("Enemy Group Spawn Variables")]
        [Space(30, order = 0)]
    
        [Tooltip("The names for all of the enemies (this should match the Prefabs!!!)")]
        public string[] enemyName = { "Enemy #1 (Tall Guy)", "Enemy #2 (Strong Guy)", "Enemy #3 (Small Guy)", "Enemy #4 (Evil Guy)" };
        [Space(10, order = 0)]
    
        [Tooltip("Amount of enemies in this level")]
        public int enemyCount;
        [Space(10, order = 0)]
    
        [Tooltip("Selects an enemy to spawn that is same value as from the list of prefabs inside the 'Spawner' Script  \n \n(This Array MUST be the same length as Enemy Count!) \n \nEnemy #1 (Tall Guy) Value: 0 \nEnemy #2 (Strong Guy) Value: 1 \nEnemy #3 (Small Guy) Value: 2 \nEnemy #4 (Evil Guy) Value: 3")]
        public int[] enemiesToSpawn;
        [Space(10, order = 0)]
    
        [Tooltip("The transforms for all Spawn Points for enemies \n \nAlso Make Sure this is set to the same as Enemy Count!!!")]
        public Vector3[] spawnPoints;
    }

as we can see, most of this isn't important, just alot of Spaces and general formatting. I will say I am becoming more familiar with Arrays which is something I am happy about!!!

And below is the REAL code (The Spawner Script):

    using UnityEngine;
    
    public class Spawner : MonoBehaviour
    
        {
            [Header("Level Specifications")]
            [Space(20, order = 0)]
        
            [Tooltip("The Prefabs for the enemies! \n \nThe order of is important!")]
            public GameObject[] entityToSpawn;
            [Space(10, order = 0)]
            
            [Tooltip("All of the Level Scriptable Objects \n \n(Need to be customised in the objects themselves!)")]
            public LevelSelect[] spawnManagerValues;
        
            [HideInInspector] public int enemyID;
            [HideInInspector] public int enemyPrefab;
            [HideInInspector] public int spawnValue;
            [HideInInspector] public int enemySpawnedCount = 0;
        
            public GameObject clearables;
        
            int instanceNumber = 1;
        
            public void SpawnEnemyGroup(int levelValue)
            {
                if (clearables != null)
                {
                    ClearEnemyGroup();
                }
        
                enemyID = spawnManagerValues[levelValue].enemiesToSpawn[enemySpawnedCount];
                // enemyID tells the loop where to go. Checks how many enemies have spawned and reacts off of that //
        
                int currentSpawnPointIndex = 0;
        
                for (int i = 0; i < spawnManagerValues[levelValue].enemyCount; i++)
                {
                    enemyID = spawnManagerValues[levelValue].enemiesToSpawn[i]; // Sets enemy Id to be the value of the current element in the array (What enemy to currently spawn) //
                    enemyPrefab = enemyID; // Set's the prefab to the correct enemy. //
        
                    GameObject currentEnemy = Instantiate(entityToSpawn[enemyPrefab], spawnManagerValues[levelValue].spawnPoints[currentSpawnPointIndex], Quaternion.Euler(0, 0, 0));
                    // Creates an enemy based on the prefab & Spawn Point Given in the Scriptable Object //
        
                    currentEnemy.transform.SetParent(clearables.transform, true);
        
                    currentEnemy.name = spawnManagerValues[levelValue].enemyName[enemyPrefab] + instanceNumber; // Sets the name to the correct prefab and increments it.
        
                    currentSpawnPointIndex = (currentSpawnPointIndex + 1) % spawnManagerValues[levelValue].spawnPoints.Length;
                    // no clue I am not gonna lie, kinda maybe think its something to do with finding the correct SpawnPoint
        
                    instanceNumber++;
                    enemyID++;
                    enemySpawnedCount++;
                }
            }
        
            public void ClearEnemyGroup()
            {
                enemySpawnedCount = 0;
                instanceNumber = 0;
                foreach (Transform child in clearables.transform)
                {
                    GameObject.Destroy(child.gameObject);
                }
            }
        }

Firstly I assigned an array of GameObjects as the prefabs, the enemies themselves called "Entity To Spawn" 
Then I referenced the Scriptable Object also as an array for a good reason, I decided to Hide all of the variables as they are not meant to be changed but may need to be accessed depending on some things...
I plan on calling this script from a button so I found no reason to call the function from start.

The first line of the function is me checking if you have already ran it, the way I check is checking if the a gameobject is null, this gameobject will be assgined in the rest of the function!
Now comes the important stuff. So the "enemyID" integer is there to essentially make sure each line of code is caught up and moved to the correct place, I originally set it to the first item in the list which is 0 (the reason it is done through a more complicated line is because it is a remnant of a different bug fix that is not relevant.)
create a for loop, and inside it, make it so the value I needs to exceed, is whatever value was plugged in to get the scriptable object. That's a complex way of explaining it one second...

So essentially I have a button, and on that button is this function, it has a "parameter" called "levelValue" this number determines what scriptable object gets ran, as we only call the scriptable object of this value, and on the player set up all scriptable objects descending.

Moving on, we check what scriptable object we are checking, and we grabs ITS enemyCount, if the loop goes above that, it ends.

immediately inside the loop we set enemyID to be the corresponding scriptable objects enemies that can be spawned Are (A list of what kind of enemies, enemy 1? enemy 3? etc.) then we set the prefab to match, as the prefabs are also assigned in synchronous order in the inspector. 

next! we instantiate a new gameobject, and set it to the correct prefab, and put it at the right spawn point, then set its rotation to be 0, 0, 0. This is because I have these gameobjects inside empty game objects, and their rotation was all weird. Next I set the instantiated objects parent to my "clearables" object, and make it so that it keeps its world space with "true". then I change the name to the corrosponding prefabname. and increment its instance number so there can be as many as I please.

The code that changes the spawnpoint index hasn't changed

Lastly, I increment the instanceNumber for the spawns, the EnemyID so it moves up all arrays its checking and EnemySpawnedCount for no reason as ive just realised it does nothing, but that's fine as I could use that to run a tracker in the future if I was so inclined.

finally an extra function at the bottom, it resets the counts, and kills every child inside the "clearables" gameobject (weird side note, for some reason when doing anythging with parents & children in unity, you must use transform in every context, I am unsure as to why, I guess it's because pivot points and transform get driven, but still, I would have imagined that just simply stating the gameobject would've been sufficient...).

and with that the spawner works flawlessly, I am really proud of this in particular as It was something I worked on A LOT, trying to make sure I fully understood scriptable objects, how they worked, what they are used for, and how to use them in the future, and I think I did exactly that, very little of this was done using help online, and the few lines that did have assistance where api related!!!

And with that all components are now in my final component! I made some small tweaks like trying to make guns apply damage to the prefabs, but that didn't work and was ultimately a waste of time, but other than that everything has been accounted for!

I have loved this module, it has given me a real opportunity to learn so much about programming, I feel I am much more confident now!
I had a decent bit of help from the teachers Paul, David & Naj. As well as help from the Student Johnny Burkett and help from the almuni Samuel White. they are credited where necessary. 
Documentation Done (Yes I added one more line so it would be neat at 1400...)
