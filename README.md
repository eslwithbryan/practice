# Call the Doctor: speaking practice

A phone-call practice activity for EL Civics #28 (Beginning Low). Students hear each line from the doctor's office, record an answer, then play back the whole call.

Everything is in one file: `call-the-doctor.html`. It has no login and collects nothing. Recordings stay on the student's device and are erased when the page closes.

## Put it on GitHub Pages

1. Create a public repository, for example `practice`.
2. Upload `call-the-doctor.html`.
3. Upload the `audio` folder.
4. Open Settings > Pages, choose the `main` branch, and save.
5. After a few minutes the page is at `https://eslwithbryan.github.io/practice/call-the-doctor.html`.

## Audio

The `audio` folder has one folder per receptionist voice (`ryan`, `sam`, `lessac`, `maya`). Each holds 35 computer-generated recordings: five fixed lines (`hello`, `problem`, `spell`, `phone`, `bye`) and one appointment line for every day and time (`monday-900.mp3`, `friday-345.mp3`, and so on). If a recording is missing, the device's own voice reads the line.

To add a voice of your own, record the same 35 file names into a new folder inside `audio` and add a line to `RECEPTIONISTS` near the top of `call-the-doctor.html`.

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
| `office1.jpg` | Receptionist (voice: ryan) | https://www.canva.com/M/MAHd-WI6t7c |
| `office2.jpg` | Receptionist (voice: sam) | https://www.canva.com/M/MAHd-6LrSoI |
| `office3.jpg` | Receptionist (voice: lessac) | https://www.canva.com/M/MAHd-cgb9Io |
| `office4.jpg` | Receptionist (voice: maya) | https://www.canva.com/M/MAHd-9bOulc |

The originals are large (about 2300 pixels wide). If you can, resize them to about 1000 pixels wide before uploading so they load quickly on phones.

## Random calls

Each new call picks one of four receptionists, one of six problems (stomach, head, back, sore throat, fever, cold), and a random day and time. The final screen shows the appointment so students can check what they heard.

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
