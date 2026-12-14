# A speaking voice for Open-PiRobot

Publish a line of text and the robot reads it aloud. The ROS 2 Jazzy node
feeds Piper a local English voice model, then sends the audio to ALSA.
Once built, speech synthesis runs on the Pi without a cloud service.

## Hear a first sentence

Connect the audio device. Check that the host exposes `/dev/snd` and that
[params.yaml](config/params.yaml) selects the correct ALSA card. From the
Open-PiRobot root, run

```bash
./Open-PiRobot.sh create voice
docker exec open-pi-voice-ia bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 param get /voice input_topic'
```

The shipped YAML sets `ollama/response`. With the default namespace this
resolves to `/ollama/response`. From a ROS shell on the same domain try

```bash
ros2 topic pub --once /ollama/response std_msgs/msg/String "{data: 'The map is ready.'}"
```

The startup greeting and your sentence test separate parts of the pipeline.
If only the greeting plays, check the publisher's topic and ROS domain.
If neither plays, inspect `./Open-PiRobot.sh logs voice` and the audio device.
Use `./Open-PiRobot.sh stop voice` to stop the service.

## Change the sound

| Parameter | Shipped value | Role |
| --- | --- | --- |
| `model_path` | `/voices/amy.onnx` | US English voice, paired with its JSON file |
| `sample_rate` | 22050 | Playback samples per second |
| `audio_device` | `plughw:2,0` | ALSA card and device |
| `startup_text` and `poweroff_text` | See YAML | Phrases at startup and shutdown |

The [Dockerfile](Dockerfile) downloads the voice and keeps Piper in its own
Python environment. It copies the YAML into the image, so rerun `create voice`
after edits. The [node](src/piper_tts/piper_tts/voice_tts.py) falls back to
`assistant/response` only if no input topic is configured.

[Open-PiRobot](https://github.com/EmDonato/Open-PiRobot) · [System architecture](https://github.com/EmDonato/Open-PiRobot/blob/main/docs/architecture.md)
