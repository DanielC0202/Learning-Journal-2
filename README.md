# Learning-Journal-2
Second Year (Retake) Learning Journal, for me to understand my problems better, report them, problem solve, and have logs.

## 24/11/26 ##

Working on the First component today, I have been trying to improve my familiarity with the new Unity Input System, so that is what this component is.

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



Component 4 is going to be level select, you have a dice, interact with it, and when you do, you pick from 6 options, and that determines what the level will contain.
