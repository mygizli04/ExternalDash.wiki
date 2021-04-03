## Why?
Why not? It's a simple way to interact with a server without bothering to go to minehut.com.

## Why is the code so bad?
ExternalDash was supposed to be a project designed to be only used by me, that's why i didn't pay any attention to how good the code is. (god please don't look into minehut.js)

## Can i get IP banned from minehut from this?
Probably not. This client sends less requests to minehut than simply opening the website, but we want to play it as safe as possible!

## The logs are too delayed!
In order to play it safe, we've made the logs only update once every 5 seconds by default. You can go into index.js, and change the [pollingInterval](https://github.com/mygizli04/ExternalDash/blob/c20dc8a2384d074712435c65092ae2487598ef5c/index.js#L4) varible to reduce the timing (I never saw a problem with 1)

## Are you going to add more features?
I plan to, but depends on if i get to it, or if other people are willing enough to add things.

## I don't trust you! What if you steal my account?
The project is open source, this means you can see and check that the only requests that are happening are to minehut and its parent company Superleague

## Can i use/adapt this project to something else?
Of course! Only condition is that **you have to give me credit**. You can use/distribute/sell it however you want **as long as you include the copyright notice**