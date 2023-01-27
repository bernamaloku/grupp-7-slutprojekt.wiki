**_First of we want to thank all of you that contributed to our project with your features! It's been a blast to work with you. And to the ones that we had to close the pull requests, it wasn't anything personal, we just had to pick some! Maybe there'll be a next time._**


##  Color gradience background when messages are submitted by **Louise**

**CSS**

```css
.item_row {
  background: linear-gradient(90deg, rgba(215,206,227,1) 0%, rgba(158,96,170,1) 75%, rgba(85,7,162,1) 100%);
}
```

##  Hover effect on input buttons by **Signe**

**CSS**
```css
#insert:hover, #remove:hover{
  background-color: transparent;
  color: white;
  transition: 400ms;
}
```

##  Added sound to input buttons by **Ignacio**

**JavaScript**
```js
const insertSound = new Audio('https://www.fesliyanstudios.com/play-mp3/5269');
const removeSound = new Audio('https://www.fesliyanstudios.com/play-mp3/6481');

insertBtn.addEventListener('click', () => {
    insertSound.play();
})

removeBtn.addEventListener('click', () => {
    removeSound.play();
})
```
