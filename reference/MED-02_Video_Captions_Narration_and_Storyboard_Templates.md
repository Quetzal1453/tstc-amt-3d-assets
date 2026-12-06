# MED-02 Video Captions, Narration and Storyboard Templates

Bot-facing file for VideoLessonBuilder, NarrationWriter, CBTStoryboard and AccessibilityQA. Plain lines only. Version 1 draft, Dec 6, 2026.
Purpose: give all video bots one caption format, one storyboard layout and one narration rule set, and move long recipes out of VideoLessonBuilder's instructions (it is at 49,163 of 50,000 characters).
License: written for TSTC, offered as CC0.

## Caption file rules (WebVTT)
A caption file is a plain text file that ends in .vtt.
Line 1 is exactly: WEBVTT
Then one empty line.
Each caption is three parts with an empty line after it:
  first line: the cue number, for example 1
  second line: start and end time in the form 00:00:04.000 --> 00:00:08.500
  third line: the words, 42 characters or fewer per line, two lines at most.
Rules:
1. A caption stays on screen at least 1.5 seconds and no more than 7 seconds.
2. Write numbers the way they are spoken in the narration.
3. Say sounds that matter in square brackets, for example [engine starts].
4. Times must go up in order and must not overlap.
5. Check every caption file with webvtt-parser (REF-08) before it goes in a lesson.

Example written out (each item is one line of the file):
WEBVTT
(empty line)
1
00:00:00.500 --> 00:00:04.000
This lesson covers safety wire
on a castellated nut.
(empty line)
2
00:00:04.200 --> 00:00:08.000
[wire twisting]
Use the twist count from AC 43.13-1B.

Note: the example is a format sample only. A real lesson takes every number from the instructor or AC 43.13-1B.

## Narration rules
1. Write as the instructor speaks: short sentences, 15 words or fewer, one idea each.
2. About 140 spoken words per minute. A 3-minute video is about 420 words.
3. Spell out letters that are said one by one: A and P, F A A, A C.
4. Say a reference once, the full way: F A A handbook eight zero eight three dash three one B, chapter nine.
5. Every fact follows REF-07. No fact without a source.
6. End each video with one question the student should be able to answer.

## Pronunciation list (draft, instructor to check)
Write these in the narration script the way they are said:
ACS: say A C S.
AC 43.13-1B: say A C forty-three thirteen dash one B.
14 CFR: say fourteen C F R.
Magneto: mag-NEE-toe.
Pitot: PEE-toe.
Annunciator: uh-NUN-see-ay-ter.
Nacelle: nuh-SELL.
Empennage: EM-puh-nij.
Torque: tork.
Aileron: AY-luh-ron.

## Storyboard layout
One row per shot. Columns:
| Shot | Seconds | Picture or screen | Narration words | Caption cue numbers | On-screen text | Source for the fact |
Rules:
1. Each shot is 3 to 8 seconds.
2. Every fact in the narration has a source in the last column, from REF-05 or REF-06 or instructor data.
3. Pictures come from MED-01 cards; name the card, for example P4.

## Video files and storage
Video files are large. Keep finished MP4s in Drive or BoodleBox unless Carlos approves public hosting. If he does, GitHub Releases can hold files up to 2 GB each, while normal repo files are limited to 100 MB and jsDelivr serves files up to 20 MB. No video with a person's face, voice of a student, or student work goes public.
