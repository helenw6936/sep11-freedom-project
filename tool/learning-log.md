# Tool Learning Log

## Tool: **phaser**

## Project: **Tennis game where balls play with players heads instead**

### 10/21/26:
* Three.js
* https://threejs.org/ 
* Installation: https://threejs.org/manual/#installation (follow project structure then Option 1 development)
    * [code](script.js) works --> https://jsfiddle.net/w43x5Lgh/  

    * starter code example to work from: [code](In -s three.js/script.js) works --> https://jsfiddle.net/w43x5Lgh/
    * does adding a shape impact the camera angle?
    * can I move the camera angle instead of the object?
    * can the angle move according to the mouse?
*  https://www.youtube.com/watch?v=uzkedMF-l4Q&list=PLbu98QxRH81KkLTN00OXhD8Y-pRVgTCnM

* q5play
* https://q5play.org/learn/ (web editor, no installation)
* https://youtu.be/MXs1cOlidWs?si=ZTZu7wzuslFxttjf
* next step: 
* focus on q5play next week: create a small moving ball to test out physics when touching something (for tennis)

### 11/3/26:
* q5play -> phaser (game engine)
* https://docs.phaser.io/phaser/getting-started/installation (installation)
* installed three.js & phaser
* https://youtu.be/jHTRu4iNTcA?si=WuFDRY9UNTOq28uq (beginning introduction to phaser)
* https://youtube.com/playlist?list=PLNwtXgWIx3rg_fv93PMDFfXahzhXxGe5Z&si=ZAWVQ6xhR7GVNAe3
    * finish the last 10 mins
    * can it work on 3d design development?
* phaser includes actions, animations, camera. (very important)
* Phaser.Actions.AlignTo();
    * items -> array of items
    * position -> position to align items 
    * offsetY -> vertical offset
    * offsetX -> horizontal offset
* Phaser.Actions.Angle();
    * optional: step / index / direction 
* Phaser.Actions.Call();
    * callback -> in a array : sent to the game object itsself as the first argument
* next week: how can i incorporate three.js into phaser
    * finish last 10 min and start on the next video

### 11/16/26
* Physics sprite & Animations
    * https://docs.phaser.io/phaser/getting-started/making-your-first-phaser-game  & https://docs.phaser.io/ 
    * added sprites
        * player can be set as a sprite with name
        * Which section should the player sprites be located in?
        * How can i add image as sprites? 
        * What does naming the sprite do?
        * https://youtu.be/m_UToxF1vTY?si=R4J_Ob_56sp6K1qE 

    * Animations
        * adding repeat -1 sets into a loop
        * framnumber to where the animation start and ends
        * https://youtu.be/ovMYA2_W6QE?si=8BBPGdcZkQ_V0-6y
    * -> controlling players with keyboard
        * update loop right, left, up, and down
        * https://youtu.be/7NZ84qQqMog?si=9JKUPVmhFOnMWkiR 
    * Next: jump and startdust
    * Finish controlling players with keyboard tutorial
    * Find another one since making changes to it is confusing

### 11/25/2026
* Finished controlling players with keyboard tutorial
* Finished controlling players with keyboard tutorial
* Found another to help: 
  * https://phaser.io/oss/examples/v4.1.0/games/firstgame/view/part7 
  * https://generalistprogrammer.com/tutorials/phaser-input-keyboard-mouse-touch-gamepad 
* Stardust
  * gives the game a purpose
  * allows players to collect stars as part of the objective
* SCORE!! (important to keep tennis game score)
  * https://youtu.be/iDUlXSnk_-g?si=wu7sQfR6wehtqRWM (fairly simple)
  * Can there be two scores at once?
  * How to make two scores at once? 
  * https://youtu.be/FtzxZF_Gjjg?si=hfFJZywE9GHl6uDo
  * What is high score?
* Next: Geometry & game object 
  * https://docs.phaser.io/phaser/concepts/gameobjects
  * https://docs.phaser.io/phaser/concepts/geometry
  * What is game object? 

### 11/30/2026
* Game object
  * (already existing sprites)
  * https://youtu.be/XdUrAfgy5sg?si=bSwi3M6FlAj71EXO
  * add to scene : add sprite to override
  * removed from scene : removes sprite to override
  * both are handlers (a placeholder name for a function that is writen that will automatically run whenever that specific event happens.)
* Geometry
  * does everything have to start with circles?
  * can I make other shapes?
  * is geometry a different category from creating shapes?
  * how to merge geometry and shapes!!
  * https://phaser.io/packs/geometry
  * x y, radius
  * useful features: points along, crossings & overlaps, transforms, constant-speed curve
* Next: learn about textures and code something with game object and geometry 

### 12/7/2026
<<<<<<< HEAD

    * Hitbox 
=======
* Pushing textures and game object & geometry later
* Hitbox
   * what is hitbox? interactive hit area
   * how is it useful? tennis racket in contact with the ball
   * https://phaser.io/oss/examples/v4.3.0/physics/arcade/view/circular-vs-trimmed-box-hitbox
   * does arcade physics hitbox have any difference?
   * https://phaser.discourse.group/t/changing-hitbox-size-and-position/14126
   * what is gravity in the context of phaser hitbox?
   * body.setSize(), setCircle(), body.setOffset()
   * https://www.youtube.com/watch?v=7rcw_9Bqso0
* Rotating hitbox?
   * https://phaser.discourse.group/t/rotating-hitboxes/15445
   * how to rotate hitbox?
   * is it relavant to phaser?
* Next: add game object, geometry, texture, and hitbox 
>>>>>>> 72a6bb4a9465fe1b04edf074dd91f1d51589c980

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
