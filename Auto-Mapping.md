# Auto Mapping

## Introduction
Auto mapping works in conjunction with the new Auto Start flag in the Live Event record. 

Version 1 everything was "Auto Start", to recap, if you are streaming to an AWS stream for an event, then player will play it. By default all new events are Auto Start in V2.

If the Live Event is set to Auto Start = off, the channel admin will need to "start" the event for it to be seen in the player. The admin can preview the stream in the Channel Admin without starting the stream.

Note: Any stream less than 5 minutes is not saved and is discarded.

## Starting the Stream
The channel admin must login to the Channel Admin console and go to Today's events and click "Start".

The channel admin can click the "start" before or after they are actually streaming with the encoder. The "start" has no effect on when the event starts recording, it starts recording as soon as the stream receives data from the encoder and is a limitation of AWS IVS. The video stream started before the channel admin hits "start" is still recorded as part of the video.

**Best Practice:** Start streaming to AWS for 2-3 minutes, then in the Channel Admin click the "Start Broadcast" button.
**Remember:** This just sets a flag in the database to allow the player to play a video stream if available. 

### Stopping the Stream
When the broadcast is done, the channel admin needs to go in to the Channel Admin console and press "Stop". This will flag the system to auto map that stream to that event soon as AWS stops receiving the stream from the encoder. The actual streaming from the encoder should be stopped within 1-2 minutes after pressing stop in the Admin console.

**Note: **If the "Stop Broadcast" is pressed and the encoder is NOT stopped, the viewers will continue to see the stream until the encoder stops. If someone opens the player or refreshes the browser after the "Stop Broadcast" is pressed, they will not see the broadcast. The "Stop Broadcast" does not push to the active viewers that stream has stopped, it is the stopping of the encoder that causes AWS to send the stop signal.

### Interruptions
If the stream from the encoder is interrupted before the stitching window is reached (this is under the control of AWS), a video will be created for each start/stop-interrupted cycle. Videos will continually be added to the event until the 'stop' is pressed by the channel admin. If you have events that you suspect will have large interruption is recommended to set AutoStart to true for those events.

Note: If an attempt to start a event for a stream which an event is already using that stream, you will get an error.

## Best Practices

`The "Start" and "Stop" Broadcast only sets a flag in the database to send the streaming URL to the player, it has no affect on AWS.`

Use AutoStart = false (thus Auto Mapping) with reliable producers broadcasting from a stable Internet connection.

### Starting the Event
 - test connectivity anytime for less than 5 minutes so its not creating a VOD asset
 - after testing do not start streaming again until 1 minute after your stitching window or the test may be added to the VOD asset
 - start broadcast 5 minutes before start time to hydrate CDN and that the DVR URL is properly mapped via AWS into the Rivur Live database
 - 2 minutes before the start time of the event have the channel admin "Start" the event. The cache is one minute, so it will take at least one minute to be active in the player

### Stopping the Event
 - after the event is over, go to the channel admin and "Stop" the broadcast. Do this BEFORE turning off the encoder stream.
 - before the end of the stitching window turn off the encoder stream

### Mappings
VOD assets will be mapped within 5 minutes of the event being "stopped".

Note: There is no "auto stop" if you forget to stop the event.
