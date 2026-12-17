# Call the Doctor: speaking practice

A phone-call practice activity for EL Civics #28 (Beginning Low). Students hear each line from the doctor's office, record an answer, then play back the whole call.

Everything is in one file: `call-the-doctor.html`. It has no login and collects nothing. Recordings stay on the student's device and are erased when the page closes.

## Put it on GitHub Pages

1. Create a public repository, for example `practice`.
2. Upload `call-the-doctor.html`.
3. Create a folder named `audio` and upload the six clips listed below.
4. Open Settings > Pages, choose the `main` branch, and save.
5. After a few minutes the page is at `https://eslwithbryan.github.io/practice/call-the-doctor.html`.

## Audio clips

Save each clip from its old address and upload it to the `audio` folder with the new name. Until you do, the page plays the clips from the old addresses. If neither copy loads, the phone's own voice reads the line.

| New file name | Old address |
|---|---|
| `appointment1-1.mp3` | https://s3.amazonaws.com/lingt-media/audio/tch_ah4gq9olul.mp3 |
| `appointment1-2.mp3` | https://s3.amazonaws.com/lingt-media/audio/tch_phr6gz60jr.mp3 |
| `appointment1-3.mp3` | https://s3.amazonaws.com/lingt-media/audio/tch_qnwggz7bd1.mp3 |
| `appointment1-4.mp3` | https://s3.amazonaws.com/lingt-media/audio/tch_08f10m8z9mg.mp3 |
| `appointment1-6.mp3` | https://s3.amazonaws.com/lingt-media/audio/tch_35mzjy3kbh.mp3 |

## Pictures

Small copies of the pictures are built into the file, so it works on its own. They are slightly soft. For sharp pictures, download the full-size versions from Canva, create a folder named `images`, and upload them with exactly these names (`.jpg` or `.png`). The page switches to them automatically.

| File name | Used for | Canva image |
|---|---|---|
| `stomach.jpg` | Start screen and "Say the problem" | https://www.canva.com/M/MAHd-Y_5X0Y |
| `head.jpg` | Headache | https://www.canva.com/M/MAHd-sJluww |
| `back.jpg` | Back pain | https://www.canva.com/M/MAHd-iXVCKs |
| `throat.jpg` | Sore throat | https://www.canva.com/M/MAHd-ubfGIQ |
| `fever.jpg` | Fever | https://www.canva.com/M/MAHd-hjsHDY |
| `cold.jpg` | A cold | https://www.canva.com/M/MAHd-sUPMho |
| `name.jpg` | "Say your name" | https://www.canva.com/M/MAHd-ZPm6DY |
| `letters.jpg` | "Spell your last name" | https://www.canva.com/M/MAHd-W15hTk |
| `phone.jpg` | "Say a phone number" | https://www.canva.com/M/MAHd-cvO6ys |
| `calendar.jpg` | "Say the day and time" | https://www.canva.com/M/MAHd-R9MA-8 |
| `bye.jpg` | "Say goodbye" | https://www.canva.com/M/MAHd-fK0ZEI |
| `office.jpg` | Receptionist photo in the call bar | https://www.canva.com/M/MAHd-WI6t7c |

The originals are large (about 2300 pixels wide). If you can, resize them to about 1000 pixels wide before uploading so they load quickly on phones.

## Random calls

Each new call picks one of six problems (stomach, head, back, sore throat, fever, cold) and a random day and time. The final screen shows the appointment so students can check what they heard.

The appointment line changes every call, so the computer voice says it. To use your own voice, record several versions and list them under `RECORDED_APPOINTMENTS` near the top of the file. Your original recording of that line is still at https://s3.amazonaws.com/lingt-media/audio/tch_ydxl0fpualk.mp3.

## Check the script before students use it

The words and pictures for each line were written without hearing the clips. Open the file in a text editor, find "EDIT THIS PART", and for each of the six lines:

- make `says` match the recording word for word
- make sure `cue`, `model`, and `pic` fit what the office asks

When every `says` line is correct, change `SHOW_OFFICE_WORDS` to `true`. Help will then show the office's words as well as the example answer.

## Add it to Canvas

Embed it on a page (HTML editor):

```html
<iframe src="https://eslwithbryan.github.io/practice/call-the-doctor.html" title="Call the Doctor speaking practice" width="100%" height="720" allow="microphone" style="border:0"></iframe>
```

Add a plain link under it as a backup, set to open in a new tab:

```html
<p><a href="https://eslwithbryan.github.io/practice/call-the-doctor.html" target="_blank" rel="noopener">Open the phone call practice</a></p>
```

If the microphone is blocked inside the Canvas app, the activity says so, lets the student practice out loud, and offers to open in a new tab.

## Make another call

Copy the file, give it a new name, and change the "EDIT THIS PART" section: title, scenario, and one entry per line. For `pic`, use the name of any picture file in the `images` folder, without the ending.

## Test on real phones

Not yet tested on real devices. Please check on an iPhone and an Android phone, in the Canvas Student app and in the phone's browser:

- the office audio plays at normal volume
- the microphone prompt appears once, after tapping Call
- the ring around the button moves while speaking
- all six answers play back at the end
