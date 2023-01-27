
### We Chat

This is a chat room forum where people can go in and message with eachother. You get the option to write a username of your choice and can delete the messages you have sent. 


***
### Group memebers:
* Berna (PL & CSS)
* Kyung Mi (JS & Firebase)
* Zipeng (JS & CSS)
* Nermin (HTML)


***

## Our contribution to this project

Since there was pretty good communication with the group, we all knew what we were going to do!

The project itself needed these criteria to be approved:
* Make a public message board 
* Page is hosted
* Everyone who visits the page can write a message & show it on the DOM
* Every project member (project leader excluded) has to contribute to other group projects at least once (the code you commit has to be approved)
* Project leader has to implement three features from other groups
* You should have a Wiki with credits about your documentation as well as other groups feature codes
* Project members are supposed to contribute 1 feature for their own group


Zipeng had the feature that made the whole page responsive

```js
@media only screen and (max-width: 600px) {
  .list {
    width: 80%;
  }
  .header {
    font-size: 18px;
  }
  .items {
    height: 300px;
  }
  .item {
    padding: 8px 16px;
  }
  .footer_input {
    font-size: 18px;
  }
}

@media only screen and (min-width: 600px) and (max-width: 800px) {
  .list {
    width: 90%;
  }
}

@media only screen and (min-width: 800px) {
}
````

Kyung Mi that this feature that adds a trash icon to the delete message button and it changes to the color red when it hovers

```css
.item {
  display: flex;
  justify-content: space-between;
  padding: 8px 38px;
}

.item_delete {
  font-size: 16px;
  transition: all 300ms ease-in-out;
}

/* Kyung Mi Feature */
.item_delete:hover {
  color: red;
  transform: scale(1.5);
}

.item_divider {
  width: 90%;
  height: 3px;
  background-color: grey;
  margin: auto;
}
```

Nermin had the feature of making the background gradient and moving on the body element

```css
body {
  margin: 3rem;
  background: linear-gradient(-80deg, #0800a6d1, #1c31d5a0, #0435d7b0, #2406ad);
  background-size: 400% 400%;
  animation: gradient 20s ease infinite;
  text-align: center;
  margin: 0;
  padding: 0;
  margin-bottom: 2rem;
}

@keyframes gradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}
```
