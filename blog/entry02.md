# Entry 2
##### 12/16/26

## Content 

After choosing my tool and learning about it in class through work days and freedom mondays, I learned more about my tool on concepts of how to correctly place my code and what each function of the phaser skeleton does. After researching Phaser documentation, I was able to drag the code onto my `phaser.html` coding space and test it out through `http-server`. Things that I tried implementing into the syntax were cursor movements and it developed into a game where phaser gravity came into play. At first, I realized that in my `create files`, my images were static, so the phaser gravity had no effect on them. After a while, I realized that I had to use `this.physics.add.sprite()` from Phaser in order to actually apply gravity to my sprites. Being able to have movement and bounce on my sprites now, I created a game where you utitilize movement to collect the stars and avoid the bombs. I also added a scoreboard on top of the screen to keep track of how many stars I've collected. 

```js
function collectStar (player, star)
{
    star.disableBody(true, true);

    score += 10;
    scoreText.setText('Score: ' + score);
}
```
In this code snippet, it shows the function of the scoreboard that is created alongside how the star disappears after coming into contact with the player sprite. This works in Phaser because Phaser 3 offers `disableBody(disableGameObject, hideGameObject)`, making both of the presets true make it so that it disappears.

```js
function hitBomb (player, bomb)
{
    this.physics.pause();
    player.setTint(0xff0000);
}
```
Another function that is similar to the one on top of this one, is when the player collides with the bomb, making the player sprite pause and setting the sprite model to a color of red, indicating that the game is over and you have to restart. 

```js
this.physics.add.overlap(player, stars, collectStar, null, this);
this.physics.add.collider(player, bombs, hitBomb, null, this);
```
This is the final code that makes the two above work. What this does is Phaser runs `collectStar` and `hitBomb` through the functions and as they come into contact, the bomb and the star disappears based on what the function does, either keeping score or freezing the entire game.

My next steps on my freedom project and learning Phaser over the break is to get into deeper and harder code of Phaser, or to re learn the basics of Phaser for a deeper understanding of syntax and placement of code. By being able to develop basic skills in Phaser, I would know how to solve this unfamiliar javascript alongside being able to apply things I learned in SEP 11 into my code.

## Sources
My main source of gathering information to learn more about Phaser is from [Phaser](https://phaser.io/) itself alongside the [Phaser documentations ](https://devdocs.io/phaser/), where I used the documentation to test out the code inside my IDE because I can see if my code actually works through `http-server`. In Phaser itself, the website gave me tricks that I could use to make my code easier to read and structure of my code in general.

## Engineering Design Process
In my engineering design process, I skipped to step 5 as I used Phaser code to create a prototype inside of my `phaser.html`, making a game that includes movement and gravity, similar to my goal design of a tennis game with a pan. By utilizing functions alongside `overlap` and `collider`, I made a collecting game which the goal is to collect all the stars without touching the bouncing bombs. My next step inside of my engineering design process is to test and evaluate my product, I'm planning on doing this by looking into the console of my `http-server` and fixing the errors.

## Skills
Skills that I learned from working on this project and testing my game out is attention to detail and organization.

## Attention to detail
How I learned attention to detail from this project is because of the consideration of code and making sure that the code works the way you intend it to work as. Being able to tinker with my syntax and learning lines of code from Phaser 3 makes me able to know what is in my code and how it works, making the little details of the code really important, especially spelling mistakes.

## Organization
Without proper organization in my code using indentations or line spacing, I would be confused throughout my project and if there is an error it would be really hard to resolve, even when I am on an IDE like this. Because of an error I would have to look into the console and possibly create more errors along the way. Being able to structure my code correctly is something that is similar to attention to detail, making me improve on both skills while looking and coding.


[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
