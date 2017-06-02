Adding content to the web page according the the video and the player time. 

Todo: 

```typescript
tagger.add(videoId, startTime, endTime, onEnter, onLeave, onTimeProgress)
```

Removing schedules events

```typescript
tagger.removeAll();
tagger.removeAllFromVideo(videoId);
tagger.removeById("ID");
```