# GOSH integration

This fork adds GOSH and YouTube target presets to the existing multi-output
dialog. The presets do not call either platform's API and do not request stream
keys automatically. They only create the correct OBS output configuration:

- Output: RTMP (`rtmp_output`)
- Service: custom RTMP (`rtmp_custom`)
- Sync start/stop with the main OBS stream: enabled

## OBS source independence

The plugin forwards the OBS program output. It does not inspect or pull the
creator's Kick, Twitch, or YouTube page. Therefore the same GOSH target works
regardless of whether the OBS scene contains:

- a webcam or capture card;
- a Kick browser source;
- a Twitch browser source;
- a YouTube browser source; or
- another local video source.

## Create a GOSH target

1. Open **Docks > Multiple output > Edit targets**.
2. Click **+ GOSH**.
3. Open the GOSH Creator Dashboard and copy **Stream Server** and **Stream Key**.
4. In the plugin's **Service** tab, paste those two values into the custom RTMP
   Server and Stream Key fields.
5. Choose an encoder or reuse the main OBS encoder, then start the target.

## Create a YouTube target

1. Open **Docks > Multiple output > Edit targets**.
2. Click **+ YouTube**.
3. In YouTube Studio, copy the primary stream URL and stream key.
4. Paste them into the custom RTMP Server and Stream Key fields.

The plugin supports OBS's RTMP, SRT/RIST, and WHIP output implementations. The
YouTube and GOSH presets intentionally use standard RTMP because both platforms
document custom RTMP server/key configuration for OBS. Account-bound OAuth
authorization is outside this plugin's output layer and is not implemented.

## Security

The plugin stores credentials in the OBS profile file
`<profile>/obs-multi-rtmp.json`. Do not share exported OBS profiles or exported
multi-output configuration files because they contain stream keys.
