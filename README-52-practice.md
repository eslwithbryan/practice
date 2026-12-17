# Answer the Phone: #52 speaking practice (Levels 2 and 3)

Students answer a work phone call, ask for the caller's name and number, and fill in a message form. At the end they check the form and listen to the whole call. It is practice only. There is no score.

- `52-bl-practice.html` is Beginning Low.
- `52-bh-practice.html` is Beginning High.
- `audio52` holds the callers' voices (152 short clips, 4 voices).

Nothing is collected. Recordings and typed answers stay on the student's device and are erased when the page closes.

## What is different at each level

| | Level 2 | Level 3 |
|---|---|---|
| Caller says | "Yes. This is Tom Baker." | "Yes. This is Tom Baker. Please ask her to call me. It's very important." (or "but there's no rush") |
| Closing line | "OK. I have the information. Thank you for calling." | "OK. I have it. I will give her the message." |
| Message form | Mr. or Ms., last name, phone number | The same, plus date, time, three check boxes, a short message, and a signature |

## Put it on GitHub Pages

The files are in the `eslwithbryan/practice` repository, next to `call-the-doctor.html`. The pages are at `https://eslwithbryan.github.io/practice/52-bl-practice.html` and `https://eslwithbryan.github.io/practice/52-bh-practice.html`.

If the `audio52` folder is missing, the page still works. The phone's own computer voice reads the caller's lines.

## Add it to Canvas

```html
<iframe src="https://eslwithbryan.github.io/practice/52-bl-practice.html" title="Answer the Phone speaking practice" width="100%" height="760" allow="microphone" style="border:0"></iframe>
<p><a href="https://eslwithbryan.github.io/practice/52-bl-practice.html" target="_blank" rel="noopener">Open the phone call practice in a new tab</a></p>
```

Use the Level 3 address on Level 3 pages. Keep the link under the frame as a backup in case the Canvas app blocks the microphone.

## The voices

The four callers are AI voices (the open Kokoro voice model), two men and two women. Nobody has listened to the clips yet. I checked that each one reads the right letters, numbers, and names, but please listen to a few before students do.

To replace a voice with a real person, record the lines in `audio52/scripts.txt` and save them with the same file names in that voice's folder.

## Change the calls

Open either HTML file in a text editor and find "EDIT THIS PART". You can change:

- **Workplaces:** free to change. The computer voice is not needed for these.
- **People the caller asks for, caller names, phone numbers:** each one has recordings. If you add one with no recording, the computer voice reads that line.
- **Directions and example answers:** the `WORDS` and `WRITE` lists.

Make the same change in both files.

Do not add names, businesses, or phone numbers from the #52 test. These pages avoid San Diego Hotel, Cruz Construction, the test callers and recipients, and the three test phone numbers.

## Sharper pictures (optional)

Small copies of the pictures are built into the pages. For sharper ones, download each picture from Canva, save it with the name below, and upload them in a folder named `images52` next to the HTML files.

| File name | Picture |
|---|---|
| `answer.jpg` | https://www.canva.com/M/MAHd--_qIPw |
| `sorry.jpg` | https://www.canva.com/M/MAHd--EXsGc |
| `repeat.jpg` | https://www.canva.com/M/MAHd-zqmyZ4 |
| `write.jpg` | https://www.canva.com/M/MAHd-2XIP40 |
| `note.jpg` | https://www.canva.com/M/MAHd-50RBoc |
| `work1.jpg` (auto repair) | https://www.canva.com/M/MAHd-8DS6xs |
| `work2.jpg` (child care) | https://www.canva.com/M/MAHd-7mw-Lw |
| `work3.jpg` (market) | https://www.canva.com/M/MAHd-wHUEvI |
| `work4.jpg` (cleaning) | https://www.canva.com/M/MAHd-_FrYJQ |
| `work5.jpg` (garden center) | https://www.canva.com/M/MAHd-_8Ie4I |
| `work6.jpg` (bakery) | https://www.canva.com/M/MAHd-zyDeqk |
| `caller1.jpg` | https://www.canva.com/M/MAHd-xb9SmM |
| `caller2.jpg` | https://www.canva.com/M/MAHd-14uMcM |
| `caller3.jpg` | https://www.canva.com/M/MAHd---xy7c |
| `caller4.jpg` | https://www.canva.com/M/MAHd-z-Uzu4 |

`letters`, `phone`, and `bye` are the same pictures as in Call the Doctor.

## Not tested yet

- Real phones, and the Canvas Student app microphone.
- How the clips sound to a person.
