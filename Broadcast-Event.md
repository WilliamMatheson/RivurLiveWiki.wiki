## Creating Live Events
The first version of auto-mapping live events to VOD will involve setting the new AutoMap option.

AutoMap = false (unchecked) there is no mapping, needs to be manually mapped.
AutoMap = true (checked). When the event is over the VOD files will be mapped to the live events with no manual mapping required.

## Channel Admin Broadcast 
AutoMap works in conjunction with the channel administrator. When AutoMap is active the event will not play until the channel admin goes to 'Today's Events' and presses the "Start Broadcast" button for that event.

Whenever the stream stops (or is interrupted), if the channel admin has not "stopped" the broadcast, those segments will be mapped to that live event. If they forget to click "Stop Broadcast" no events can be started for that stream until the first one is stopped.

The channel admin can stop the streaming then go into the portal and press Stop Broadcast.
If the channel admin presses Stop Broadcast before the stream is shut down, it will interrupt the stream, map the videos then continue to create unmapped videos.

## Considerations
If you do not want tests and pre-video mapped to the live event then make sure the stream is stopped, then start the stream and then go "start" the broadcast.

Videos under 5 minutes are not saved, so tests can be under 5 minutes does not cause a bunch of junk.

When stopped, it will still wait the stitching window before it fires stopped.

When DVR is enabled can take up to 2 minutes for video to be played as AWS pools some video first. Without recording is almost instant.