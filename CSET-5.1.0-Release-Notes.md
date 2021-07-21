# CSET 5.1.0

Planned release on May 2013

## New Features and Enhancements 🆕

The Questions screen was modified to add headings. New standards were added. The standards and analysis functions were modified to accommodate the CNSSI baseline and overlay.

## Issues:

* There is a known issue related to the H.264 codec that CSET uses to display the video tutorials. It is related to the MP4 wrapper on the Windows Presentation Foundation (WPF) 4.0 media element.This issue is manifest when trying to play the videos on a secondary monitor. When attempting to dragthe video player across to the second monitor the player will lockup or crash. CSET has programmed the player to remain in the primary monitor only.
* There is a known issue in the .NET Framework that affects the CSET application. CSET 5.1 may crash while opening the questions screen. If this occurs you can resolve the issue by getting the latest updates for the .NET Framework through Windows Update.
