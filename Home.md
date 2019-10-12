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

### Switching Scenes

The `Game` class needs a `scene` array in its config which contains all the existing scenes:

```JavaScript
export class Game extends Phaser.Game {
  constructor () {
    super({
      ...
      scene: [
        StartScene,
        Boot
      ]
    })
  }
}
```

The scenes need a key when calling super
```JavaScript
constructor (config) {
  super('Boot')
}
```
or
```JavaScript
constructor (config) {
  super({     
    key: 'Boot',
    ...config
  })
}
```
You can then change the scene inside of a scene by calling `this.scene.start(sceneKey)`

```JavaScript
this.scene.start('Boot', { myDataString: 'This is the data string' })
```

Get the passed data in the new scene via the `init` function
```JavaScript
init (data) {
    console.log('got data on init:', data)
  }
```

### Events
Emit events between scenes:

```JavaScript
// subscribe
this.scene.get('ScoreOverlay').events.on('eventName', (data) => {
  console.log('got data from test event', data)
})
```

```JavaScript
// emit
this.events.emit('eventName', { time: 1337 })
```