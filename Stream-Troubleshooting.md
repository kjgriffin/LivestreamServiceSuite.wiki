A guide to identifying and resolving issues encountered while streaming.

## Contents

1. [Metallic Buzzing Distorting Stream Audio](#Metallic-Buzzing-Distorting-Stream-Audio)
2. [Insufficient Uplink Bitrate to Maintain the Stream](#Insufficient-Uplink-Bitrate-to-Maintain-the-Stream)
3. [PIP Hymn setup actions do not execute](#PIP-Hymn-setup-actions-do-not-execute)
4. [No Audio Coming into OBS](#No-Audio-Coming-into-OBS)
5. [Uploaded Slides not Appearing in OneDrive](#Uploaded-Slides-Not-Appearing-In-OneDrive)
6. [Parlor video feed cuts out and screens display black](#Parlor-video-feed-cuts-out-and-screens-display-black)
7. [Integrated Presenter crash on first camera control command](#Integrated-presenter-crash-on-first-camera-control-command)

## Metallic Buzzing Distorting Stream Audio

### Issue

The livestream audio suffers from a pulsed metallic buzzing.  This artifact is introduced on the streaming computer, so the soundboard operator won't hear it on the monitor headphones, but viewers at home may report it in the chat.  It can be confirmed by taking a device (e.g. your smartphone), plugging in a headset, and tuning into the ongoing stream on YouTube.  The artifact is discernable in [this example](https://www.youtube.com/watch?v=aLYD5viQLgk&t=620s).

### Solution

This issue is rare, but when it occurs, the streaming computer must be rebooted.  If possible, address the issue at a suitable time, e.g. during a hymn:

1. Acknowledge reports of the issue by posting in the live chat.  Inform the remote worshippers that the stream will be interrupted briefly while the issue is addressed.  **DO NOT** end the live event.

2. In OBS, stop streaming, stop recording.  Disconnect Integrated Presenter from switcher.  Close Integrated Presenter, OBS, and Chrome.  Reboot the PC.  **N.B.** If given the choice between _Restart_ and _Restart and Install Updates_, select **_Restart_**.

3. As soon as the PC has rebooted, log in, launch Chrome/YouTube Studio, OBS, and Integrated Presenter.  Connect to switcher, open the slide deck, and find the slide matching the current point in the worship service or Bible study, whichever is ongoing at the time. The 't' key will take any automation actions (camera shots, graphics) associated with that slide.

4. Once the program output is as you expect it to be, start recording and start streaming in OBS.  Watch the status indicator in YouTube Studio.  Within 30 seconds, it should have buffered enough data to resume distributing the stream, and the status light should return to green/excellent.

5. Post in live chat: apologize for the interruption and state that the audio should be fixed and the stream resumed.  Look for confirmation from viewers that all is well.  If you have a device (e.g. smartphone) + headset handy, tune into the stream and listen to confirm the audio is clean.

    **Note**: Rarely, one reboot doesn't solve the audio problem and a second reboot is required.

6. After service, make a note in the operator's log book as to when the issue happened.  When collecting the recordings, get both segments.  Put a note (e.g. txt file) in the livestream recordings and livestream audio recordings folders indicating the recordings are segmented between two files.  The post-processing operator can combine the segments later in an editor.

## Insufficient Uplink Bitrate to Maintain the Stream

### Issue

Due to congestion somewhere between the computer and YouTube (e.g. Wi-Fi network, within an ISP), OBS cannot send the ~10Mb/s required to maintain the 1080p stream.

### Solution

**TODO**: Document how to reduce the bitrate in OBS, e.g. drop to 720p or 540p.

## PIP Hymn setup actions do not execute

### Issue

PIP Hymn setup actions are skipped and do not execute: 

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/IntegratedPresenter/img/ConditionalsExecuting.png)

### Solution

PIP Hymn setup actions require Integrated Presenter Condition 2, which is disabled by default:

![image](https://github.com/kjgriffin/LivestreamServiceSuite/blob/master/Documentation/IntegratedPresenter/img/ConditionsDefault.png)

Enable Condition 2 so that the actions will execute.

## No Audio Coming into OBS

### Issue

OBS shows no audio signal - the VU meters show no audio is present.

### Solution 1

In OBS, in "Sources", click on "Dante 1/2".  On the "Device" line, it may show something like "device not configured".  Click on "Properties", and select "DVS Receive 1-2 (Dante Virtual Soundcard)".  Check there sound is now coming from the SQ6.  Check that "DVS Receive 1-2 (Dante Virtual Soundcard)" is displayed on the Device line.

### Solution 2

In the Windows search bar, search for "Dante".  From the search results, open "Dante Virtual Soundcard".  Click the `Stop` button at the bottom.  The button will change to read `Start`.  Click `Start`.

## Uploaded Slides not Appearing in OneDrive

### Issue

You've uploaded your slides to the dated folder on `livestream-slides`.  When you arrive Sunday, the streaming computer shows that OneDrive folder is empty.  Also, trying to copy older files from `livestream-slides` or `livestream-serviceprep` to C: results in _Error 0x8007016a : Cloud File provider Is Not Working_.

### Solution: 

The cause is not yet known, but the computer can get signed out of OneDrive, meaning the local folder is not syncing with the cloud.  To resolve this:

1. Find the OneDrive cloud icon in the taskbar.  It may have a line or red 'X' through it indicating it's disabled.
2. Right click the icon and when prompted, sign in using the provided credentials.
3. OneDrive will begin syncing immediately, and your slides should be available within a minute or two.

## Parlor video feed cuts out and screens display black

### Issue

After launching OBS and Integrated Presenter, the feed to the parlor TVs cuts out and the screens go black.

### Solution:

We suspect that devices get confused when exchanging EDID (Extended Display Identification Data).  To solve this:

1. Go to the equipment rack containing the switcher.
2. On the shelf below the switcher, locate the HDMI distribution unit (see attached photo).
3. Reset the distribution unit by pressing its RESET button.

![HDMI-distribution-unit](https://github.com/user-attachments/assets/e0d56f89-74a4-45fa-8b66-c2aa17ad1e2a)

## Integrated Presenter crash on first camera control command

### Issue

You've opened Integrated Presenter, connected to switcher, loaded your slide show, and Integrated Presenter has sat idle for 20+ minutes before worship service.  You take the slide for prelude, where the first commands are issued to position the cameras.  Integrated Presenter crashes due to a missing DLL - `System.IO.FileNotFoundException`.

What has happened is that Windows defaults to default to extracting native DLLs to "%TEMP%/.net", where we're then at the mercy of whenever Windows decides to run a cleanup.  The DLL has been removed by Windows and isn't present when Presenter calls on it, resulting in the exception and crash.  More information on this - [Microsoft site](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview?tabs=cli)

### Solution

Create an environment variable called: `DOTNET_BUNDLE_EXTRACT_BASE_DIR` and provide a suitable path to a folder you have created, for example `C:\\.net`.  Next time Integrated Presenter is launched, it will extract to this directory which isn't subject to Windows automatic cleanup.
