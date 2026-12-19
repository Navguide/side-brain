# Privacy

Last updated: 19 December 2026

Side Brain has no server of its own. Its maker receives no recordings, transcripts, summaries, keys or usage data.

**What the app records.** Sound from the microphone, only after you start a recording and until you stop it, or it stops itself after an hour without speech, on a low battery or when the phone is nearly full. Android shows a notification and a microphone indicator while it records. If you turn on "Bluetooth microphone", the sound comes from the microphone of your connected earphones instead of the phone's; while such a recording runs, Android treats the earphones as if they were on a call.

**Where it goes.**
- Your Google Drive: audio, transcript, summary, notes and a small index file, in the folder you choose. If you tell the app which speaker is you, your own words from each recording are also kept as a text file in a folder called "My thinking" there. The app can see only files it created and folders you pick.
- A private app area in your Google Drive: your app settings and your Gemini key, so your other phones need no setup. If you let the app learn your voice, a sample of about 45 seconds, cut from one of your own recordings, is kept there too.
- Google's Gemini service: audio and transcript text, sent with your own key so it can write the transcript, the summary, the suggested follow-ups and the answers to questions you ask. Your voice sample, if you made one, is sent with each recording so your lines can be labelled with your name. Google's terms for that service apply.
- Your Gmail, only if you connect an account for drafts: the app saves drafts there for you to check and send yourself. It cannot send mail and has no code that does, although the permission Google offers for saving drafts would allow it. To continue an existing conversation it reads your latest mail with the person you are writing to, and that mail is sent to Gemini together with the meeting so the draft fits it. It reads no other mail.
- Your "Email style" and "Names list" documents in your Drive folder are read by the app and sent to Gemini when it writes a draft or a transcript.
- Wispr Flow, only if you connect it in Settings: you sign in on Wispr's own page, and the app never sees your password. It then reads the list of your Notetaker meetings, their transcripts and which speaker in them is you, and brings them in as recordings without audio; from there they are handled like any recording (your Drive, and Gemini for the summary). It reads only: it never changes or deletes anything in Wispr. The pass Wispr gives is kept encrypted on the phone and is removed by "Disconnect".
- GitHub: the app checks this page for a newer version. It sends no information about you or your recordings.

**On your phone.** Audio is removed from the phone once it is saved in your Drive and transcribed. Your Gemini key is stored encrypted.

**Google user data.** Information received from Google APIs is used only to provide the features above. It is not sold, used for advertising, or shared with anyone else. The app's use of it follows the Google API Services User Data Policy, including the Limited Use requirements.

**Deleting your data.** "Clear everything on this phone" in Settings removes everything the app keeps on the phone. "Forget", beside the voice sample in Settings, removes the voice sample from the phone and from your Google account. Each recording has a Delete button, which removes it from the phone only or also moves its folder in your Drive to the bin. You can also delete files in your Drive as you would any other file. To remove the private app area, open Google Drive on the web, then Settings, Manage apps, Side Brain, Delete hidden app data. You can end the app's access to Drive or Gmail at myaccount.google.com/permissions.

**Contact.** The support address shown on the Google sign-in screen.
