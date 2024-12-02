# FAQs

## How do I get access to the admin controls?
Pibox comes with admin controls to pause/resume playback, end the current Session or skip the current track.

You can enable these for yourself by tapping/clicking the Pibox logo on the home screen 7 times, as seen in the video below.

_Note: If you refresh the page, you'll need to follow this process again to re-enable them._

https://github.com/user-attachments/assets/bed92513-dcee-4a1f-b8f9-aaa9409204ee


## How do I configure Pibox to work with Mopidy-Local?
1. Ensure [Mopidy-Local](https://github.com/mopidy/mopidy-local) is installed and configured correctly
2. Set `pibox/offline` to `true` in your Mopidy configuration file, e.g:

   ```properties
   [pibox]
   enabled = true
   offline = true
   default_skip_threshold = 2
   ```
   _Note: You don't need to set the `default_playlists` property_
3. Restart Mopidy

You can now start a new Session without selecting a playlist. Pibox will play from your local library if nothing is queued.

