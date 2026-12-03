# Smart Trash Sorter

a two-bin trash sorter: a camera sees what u drop in, a tiny neural net guesses what it is, and an Arduino flips it into recycling or trash

**[writeup](https://sheheryar.xyz/smart-trash-sorter/)** · [the classifier](classifier.py) · [MobileNetV2](https://www.tensorflow.org/api_docs/python/tf/keras/applications/MobileNetV2) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/classifier-results.png" width="900" alt="Three photos run through the classifier: a water bottle labelled water bottle 94.9% and sent to recyclable, a banana labelled banana 82.4% and sent to trash, and a cardboard box labelled mortarboard 62.0% and sent to trash">

*real output from [`classifier.py`](classifier.py) on three photos. the bottle and the banana are right. the cardboard box is apparently a graduation cap, so it goes in the trash. (photos: [Benjamin Ikuta](https://commons.wikimedia.org/wiki/File:Glaceau_Smartwater_20oz_bottle.jpg), CC BY-SA 4.0 · [robin_24](https://commons.wikimedia.org/wiki/File:Banana_isolated_on_white.jpg), CC BY 2.0 · [Ida Neergaard](https://commons.wikimedia.org/wiki/File:Papkasse_genbrugssymbol.jpg), CC BY-SA 4.0)*

## What is it?

u hold something in front of the camera, and it decides which bin it goes in. it watches the camera feed for motion, figures out whats in view, and sends one character over USB serial to an Arduino: `R` for recyclable, `T` for trash. the Arduino moves the flap.

its a prototype, so treat what it says as a suggestion, not ur local recycling rules. (see: the cardboard box.)

## How it works

```mermaid
flowchart LR
  C["IP / USB camera"] --> M["motion detection<br/>(frame difference)"]
  M -->|"something moved"| B["classify a burst<br/>of 5 frames"]
  B --> V{"majority vote"}
  V -->|"R"| A["Arduino over USB serial<br/>9600 baud"]
  V -->|"T"| A
  A --> S["sorting flap"]
```

1. [`main.py`](main.py) reads frames from the camera and measures how different each one is from the last
2. when the motion goes over a threshold, it classifies a short burst of frames, so one blurry frame cant ruin it
3. [`classifier.py`](classifier.py) runs [MobileNetV2](https://www.tensorflow.org/api_docs/python/tf/keras/applications/MobileNetV2) through [TensorFlow Lite](https://ai.google.dev/edge/litert) and maps the best [ImageNet](https://www.image-net.org/) label to `R` or `T`
4. the majority vote goes to the Arduino over serial at 9600 baud

the model only knows the 1000 ImageNet classes, so keyword rules pick the bin. labels with words like `bottle`, `can`, `cardboard` or `paper` go to `R`. labels like `banana`, `pizza`, `napkin` or `food` go to `T`. anything under `MIN_CONFIDENCE` is ignored, and if nothing in the burst is confident, it picks `T`, the safer bin.

the keyword lists are short and live right at the top of `classifier.py`. change them for whatever ur sorter handles and the rules where u live.

## Hardware

- a camera OpenCV can open ([IP Webcam](https://play.google.com/store/apps/details?id=com.pas.webcam) on an old phone works, or a USB camera)
- a computer or Raspberry Pi that can run Python and TensorFlow Lite
- an Arduino plugged in over USB
- a two-way sorting flap driven by the Arduino

the Arduino sketch and the mechanism arent in this repo. the sketch just needs to read `R` or `T` from serial and move the flap that way.

## Running it

needs Python 3.10+ and a camera + Arduino plugged in.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

before u run it, change the settings at the top of [`main.py`](main.py):

| setting | what it is |
|---|---|
| `SERIAL_PORT` | ur Arduino, like `/dev/ttyACM0` or `COM3` |
| `BAUD_RATE` | has to match the sketch (default `9600`) |
| `cv2.VideoCapture(...)` | ur camera URL or device number |
| `MOTION_THRESHOLD` | tune it for ur lighting and camera angle |

on Linux u might need to be in the `dialout` group to open the serial port. `ls /dev/ttyACM* /dev/ttyUSB*` shows whats plugged in.

on a Raspberry Pi it installs `tflite-runtime`, everywhere else [`ai-edge-litert`](https://pypi.org/project/ai-edge-litert/). the classifier works with either.

## Files

| path | what it is |
|---|---|
| [`main.py`](main.py) | camera loop, motion trigger, Arduino commands |
| [`classifier.py`](classifier.py) | TensorFlow Lite inference and the sorting rules |
| [`models/mobilenet_v2.tflite`](models/mobilenet_v2.tflite) | the quantized MobileNetV2 ImageNet model |
| [`models/labels.txt`](models/labels.txt) | the ImageNet labels |
| [`requirements.txt`](requirements.txt) | Python dependencies |

## Acknowledgments

the model is the quantized [MobileNetV2](https://www.tensorflow.org/api_docs/python/tf/keras/applications/MobileNetV2) ImageNet model from TensorFlow. only the runtime model and labels are in the repo, no training checkpoints.

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/smart-trash-sorter)
