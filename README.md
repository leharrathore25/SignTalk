# SignTalk

Real-time recognition of Indian Sign Language signs from webcam video. Built as a team capstone project at NMIMS under the supervision of Dr. Vaishali Kulkarni. This repository is a fork of [reubenjrouse/indian-sign-language-translation](https://github.com/reubenjrouse/indian-sign-language-translation), where my teammate Reuben Rouse and I built the project together.

## How it works

1. **Keypoints:** MediaPipe Holistic extracts hand, pose and face landmarks from each frame.
2. **Model:** an LSTM (`lstm.h5`) classifies a window of keypoint frames as one of six signs: *beautiful, blind, deaf, happy, loud, quiet*.
3. **App:** a Flask web app (`main.py`) streams webcam frames from the browser, runs the model and shows the predicted sign.

## Files

| File | Purpose |
|---|---|
| `ActionRecognition.ipynb` | Data collection and LSTM training |
| `main.py` | Flask app for live recognition |
| `test_model.py` | Quick model test |
| `researchpaper.tex`, `Intro&Abstract.pdf` | Project write-up |

## Running it

```bash
pip install -r requirements.txt
python main.py
```
