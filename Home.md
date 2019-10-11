# Welcome to the elemettch wiki!

## About
This project was created during the Hetzner GameJam 2019

This wiki is for purposes of learning Phaser and sharing useful infos on how to do stuff.

## How To
### On Click Events 

#### Global
```JavaScript
this.input.on('pointerdown', (e) => {
  console.log('clicked', e)
})
```

#### Images
General onClick/pointer down
```JavaScript
const logo = this.add.image(400, 150, "logo")
logo.setInteractive()
logo.addListener('pointerdown', () => {
  console.log('pointerdown image')
})
```

Change texture of Image (that means: change the image)
```JavaScript
logo.setTexture('newKey')
```

#### Text
Update text of Text element
```JavaScript
const clickCountText = this.add.text(100, 200, '')
text.setText(`Button has been clicked ${clickCount} times.`)
```