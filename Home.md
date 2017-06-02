# Usage 

## In you page
Insert your player component. You can either insert a specific player such as ```youtube-player``` or ```vimeo-player``` or the generic player component ```generic-player```. 

```html
<youtube-player *ngIf="_playerController" [ctrl]="_playerController"></youtube-player>
```

## In your controller 
You need to instanciate your controller. 

```typescript
constructor(){
   this._playerController = new VideoTaggerPlayerController();
}
```

### Controlling your player
#### Basic actions

Thanks to your controller, you can access the command and performs basic actions on the player such as:
* ```this._playerController.cmd.play()``` play video
* ```this._playerController.cmd.pause()``` pause video
* ```this._playerController.cmd.stop()``` stop video
* ```this._playerController.cmd.yourCommand()``` see the whole liste of basic command 
* ...

#### Using modes 

To add a more complexe behavior on your player you can add a ```PlayerMode```
 
To create your own player mode, extends the ```PlayerMode``` class and implement the abstract methods:

```typescript
abstract onStateChanged(newState: PlayerState);
    
abstract onPlayProgress(time: number);
```

#### Adding new custom commands

TODO 

### Listening to player events 

You can access player events by accessing the ```event``` property. 

List of available events are [here](/Player-Event)

```typescript
this._playerController.event.ready.subscribe(
    () => {
        console.log('Player is now ready, have fun!');
    }
);
```

# How it works ?

## Modes

## Provider

### How it works ?

### Built in provider
#### Youtube
#### Vimeo

### Add new providers

# Video tagger module ? 