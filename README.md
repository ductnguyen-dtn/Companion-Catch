# Companion Catch

A desktop app that watches a camera or video file and shows an alert when someone
appears to have fallen. I built it in high school in 2023 after seeing my grandmother
fall in her kitchen and volunteering at a senior home.

Winner, Congressional App Challenge.

![The app detecting a staged fall and showing an alert](media/app-fall-alert.gif)

The app labels the fall as sitting at first, then shows the alert about two seconds
later.

## How it works

`app.py` runs MediaPipe Pose on every frame to find 33 body landmarks. Once every 20
frames with a person in view, it checks their positions:

- **Falling:** the nose is lower than either knee, or a second check on the
  horizontal position of the nose, shoulders and knees passes.
- **Sitting:** the left and right knee angles add up to less than 170 degrees.
- **Ignore area:** you can draw a box around a place where lying down is normal, such
  as a bed. If more than 15 landmarks are inside it, the alert is suppressed.

When it detects a fall, a pop-up appears on the same computer.

`Inference.py` is a separate experiment. It feeds pose landmarks to an LSTM that
labels motion as fall, sit or walk. The desktop app does not use it, and the trained
weights (`model.pt`) are not in this repo, so it will not give useful results as is.

### Ignore area

Here the bed is marked as an ignore area, so lying down on it does not set off an
alert (2x speed):

![Drawing an ignore area over a bed](media/app-ignore-area.gif)

### Pose tracking

![Pose tracking during a staged fall](media/fall-demo.gif)

## Results on the sample clips

I ran the detection code in `app.py` on the sample clips in December 2026, with no
ignore area drawn.

| Clip | Shows | Result |
|---|---|---|
| `old_fall.mp4` | fall | detected |
| `old_fall2.mp4` | fall | detected, but switches between falling and sitting |
| `old_fall3.mp4` | fall | detected |
| `old_fall5.mp4` | fall | missed, labeled as sitting |
| `old_sit.mp4` | sitting | correct |
| `fp_fall.mp4` | lying down on a bed | false alarm |

This is six clips, so it is a check that the code runs, not a measure of accuracy.

## Run it

You need Python 3.9 and a webcam. The app opens the default camera when it starts.

```bash
git clone https://github.com/ductnguyen-dtn/Companion-Catch.git
cd Companion-Catch
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS or Linux
pip install -r requirements.txt
python app.py
```

Press **Start** to begin, **Browse Video** to use a file, and **Draw Area** to mark an
ignore area by clicking two opposite corners.

## Current limitations

- The rules look at one frame at a time, so lying down on purpose looks like a fall.
- The sitting check runs last and can hide a real fall.
- After the first fall, the alert state does not reset until the app restarts.
- Alerts only appear on the computer running the app.
- The app crashes at startup if there is no webcam.

## Files

| Path | Contents |
|---|---|
| `app.py` | the desktop app |
| `app_area.py` | an earlier version, used to test drawing the ignore area |
| `Inference.py` | the LSTM experiment |
| `docs/waicy-2023-slides.pptx` | competition slides from 2023 |

The slides describe the planned system, so some features in them, such as the LSTM
inside the app, encryption and caregiver notifications, are not in this code.

My brother built the [project website](https://github.com/quacklerzz/Companion-Catch-Web).
