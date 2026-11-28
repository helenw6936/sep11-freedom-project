# Entry 1
##### 11/9/26

## Content

The tool that I have decided to use for my SEP 11 freedom project is called phaser. I chose phaser because after I started looking through the tool list for my projects based on my ideas and tested out different ones before deciding on it. Originally, I wanted to explore q5play as a game engine along with three.js, but aftering installing it in my terminal and reading out the basic codes, I realized that three.js as a 3D design tool didnt fit well with my project and q5play was a bit too challenging for me to allow me to focus on making my project and also learning it so I switched to a 2D game engine phaser as my final tool. After sticking and installing phaser, I tinkered with my tool by watching a few starter explanation tutorials then the basic code document and downloaded the code assets into my terminal. I then created a sky and put a png of a bomb in the middle to test out how it would work. 

The code that I used to do my tinkering includes the skeleton for making a phaser game. 
```js
 var config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,
    scene: {
        preload: preload,
        create: create,
        update: update
    }
};

var game = new Phaser.Game(config);

function preload ()
{
      this.load.image('sky', 'assets/sky.png');
    this.load.image('bomb', 'assets/bomb.png'); 
}

function create ()
{
      this.add.image(400, 300, 'sky');
    this.add.image(400, 300, 'bomb');
}

function update ()
{
}
```
When I did my tinkering, I was required to do it inside of an html file, as that is where the page is hosted and where I could see the result of my code easily. In my code, the `var config` enables phaser to render its canvas system and its physics before launching the actual game instance where the user codes. The `function preload` of the code allows the interface to load things that I inputted inside of my directory like the `sky` and the `bomb` before the `function create` loads. The create is basically the code actually showing on the http-server and then the `function update` is somewhere that I can put inputs inside of. Things like movement and actions that the sprite does is the purpose of the `function update`. 

For my project itself, I have decided to make a 1v1 tennis game where its vice versa with players being tennis balls playing with humans using a pan. The purpose of my project is for people to get play tennis online as as im a big player myself and not have to stress about it.

## Sources

The links I initially used to tinker with [Three.js](https://threejs.org/) and [Q5play](https://q5play.org/learn/) helped me with the initial download and also made me realize that it wasn't fit for me. ][Phaser](https://phaser.io/) is the final tool that I decided to settle with and tinkered with it in my [learning log](../../tool/learning-log.md). 

## Engineering Design Process

My Enginnering Design Process right now is that I am tinkering with my chosen tool phaser. I'm currently working on my base starter codes so that I can become used to phaser and use their `preload`, `create`, `update`, and `config` my next step is to continue exploring my tool phaser and what it can do until I can make my game after learning what is needed with the basic designs and javascript codes, and implement a sprite into my code that can be used to move for my tennis game. 

## Skills

Two major skills that I have learned during this process was how to learn and organizations.

#### How to learn

How to learn was a important skill that I continue to build on when writing my blog and choosing my tools on my project, after changing tools, installing them, and learning to tinker with them little by little, I continue to learn on my own and be able to know how to learn in a way that would benefit me instead of just doing it. 

#### Organization

Organization is really important in this process especially in my learning log because intially having to choose and figure out what tools I wanted to use, I had to organize them and how I tinkered with them in my learning log. Organization in this context is really important to help me keep track of what I learned and what I could do with what I learned so its easy to manage the tool. 

[Next](entry02.md)

[Home](../README.md)