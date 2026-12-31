---
title: "Blind Apps"
subtitle: "A Directory of 251 Apps and Tools Created by Developers Who Are Blind or Have Low Vision"
description: "A directory of apps and tools made by blind and low-vision developers, with a link to each, its platforms, its technology, and statistics about the collection."
author: "Jamal Mazrui"
date: "December 2026"
version: "v1.31.0"
lang: en-US
license: "CC BY-SA 4.0"
license_url: "https://creativecommons.org/licenses/by-sa/4.0/"
keywords:
  - accessibility
  - assistive technology
  - blind developers
  - JAWS
  - low vision
  - NVDA
  - screen reader
  - VoiceOver
---

Version 1.31.0, December 2026

## Introduction {#introduction}

This directory lists 251 apps and tools made by 64 developers who are blind or have low vision. It is a companion to [Blind Developers][blind-developers], which profiles the people. This page puts the apps first, so you can find a tool by name, platform, or purpose.

An app is included when all of the following are true, the same tests Blind Developers uses:

- The developer is blind or has low vision.
- The developer created or led the app. Team software counts when the developer was a creator or a development lead.
- A working public link leads to where the app can be obtained and used.
- The app has been actively developed or maintained in 2020 or later.

Blind Developers shows up to three apps per person. This directory has no such limit: it includes every app that meets the tests and has a verified link.

Each app has a heading that links to where you can get it, a one-sentence description, and fields in alphabetical order: Available from, Category, Developer, Platform, and Tech, the last naming the programming languages, other key technology, and any AI involved, where known; an AI marked "(to build)" helped make the app rather than running inside it. The Developer field links to that person's entry in Blind Developers. Apps are listed alphabetically by title, ignoring a leading A, An, or The, under a heading for each letter. Statistics come next, and appendixes group the apps by platform, by category, and by developer.

Each app belongs to its developer and keeps its own license. This directory's own text is available under [CC BY-SA 4.0][cc-by-sa]. It is English-language in scope. Its companions are [Blind Authors][blind-authors], [Blind Presenters][blind-presenters], and [Blind Creators][blind-creators].

## Table of Contents {#table-of-contents}

- [Introduction](#introduction)
- [By the Numbers](#by-the-numbers)
- Apps by letter: [0-9](#letter-0-9), [A](#letter-a), [B](#letter-b), [C](#letter-c), [D](#letter-d), [E](#letter-e), [F](#letter-f), [G](#letter-g), [H](#letter-h), [I](#letter-i), [J](#letter-j), [L](#letter-l), [M](#letter-m), [N](#letter-n), [O](#letter-o), [P](#letter-p), [Q](#letter-q), [R](#letter-r), [S](#letter-s), [T](#letter-t), [U](#letter-u), [V](#letter-v), [W](#letter-w), [Y](#letter-y), [Z](#letter-z)
- [Apps by Platform](#apps-by-platform)
- [Apps by Category](#apps-by-category)
- [Apps by Developer](#apps-by-developer)

## By the Numbers {#by-the-numbers}

The directory holds 251 apps from 64 developers, an average of 3.9 apps per developer (median 2). Of these, 31 developers have one app each; the most prolific are listed below.

### Reach across platforms {#stats-reach}

A platform is the kind of place an app runs: an operating system, the web, a device, or another program the app lives inside, such as a screen reader, the REAPER audio workstation, a music device's own software, or an AI coding tool.

- Windows only: 78 apps.
- More than one platform: 59 apps.
- Living inside another program (a screen reader, REAPER, a music device's software, or an AI coding tool): 84 apps.
- Linux, macOS, and Windows together: 18 apps.
- Desktop (Linux, macOS, or Windows): 130 apps.
- Phone or tablet (Android or iOS): 34 apps, of which 8 run on both.
- Screen reader extensions (JAWS scripts and NVDA add-ons): 76 apps.
- Widest reach: [Clipman](#clipman), on 5 platforms (Android, iOS, Linux, macOS, Windows).
- Co-created by two developers in this directory: 7 apps.

### Apps per platform {#stats-platform}

Most first; an app on several platforms counts once for each.

- [Windows](#platform-windows): 118
- [JAWS](#platform-jaws): 45
- [macOS](#platform-macos): 44
- [NVDA](#platform-nvda): 32
- [iOS](#platform-ios): 27
- [Linux](#platform-linux): 22
- [Web](#platform-web): 21
- [Android](#platform-android): 15
- [Claude Code](#platform-claude-code): 5
- [GitHub Copilot](#platform-github-copilot): 2
- [REAPER](#platform-reaper): 2
- [watchOS](#platform-watchos): 2
- [Ableton Move](#platform-ableton-move): 1
- [Codex CLI](#platform-codex-cli): 1
- [Fire OS](#platform-fire-os): 1
- [Gemini CLI](#platform-gemini-cli): 1
- [Hardware](#platform-hardware): 1
- [Wear OS](#platform-wear-os): 1

### Apps per category {#stats-category}

Most first; each app has one category.

- [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts): 68
- [Audio and video production](#category-audio-and-video-production): 26
- [Productivity and daily living](#category-productivity-and-daily-living): 25
- [Files and system utilities](#category-files-and-system-utilities): 22
- [Developer tools and libraries](#category-developer-tools-and-libraries): 20
- [Media and listening](#category-media-and-listening): 16
- [Documents and reading](#category-documents-and-reading): 15
- [Screen readers and speech](#category-screen-readers-and-speech): 15
- [Communication](#category-communication): 11
- [AI and visual assistance](#category-ai-and-visual-assistance): 9
- [Accessibility testing and remediation](#category-accessibility-testing-and-remediation): 7
- [Games and game engines](#category-games-and-game-engines): 7
- [Education and training](#category-education-and-training): 6
- [Braille and tactile](#category-braille-and-tactile): 4

### AI {#stats-ai}

From the Tech field, where "(to build)" marks an AI used to make the app rather than one the app uses.

- Using AI while it runs: 19 apps.
- Built with the help of an AI: 32 apps.

### Programming languages {#stats-languages}

Counted from the Tech field, which is filled in for 188 of the 251 apps; an app written in two languages counts once for each. Most first.

- Python: 51
- JAWS scripts: 44
- C#: 14
- Swift: 14
- JavaScript: 9
- Rust: 9
- C++: 7
- HTML: 5
- CSS: 3
- PowerShell: 3
- C: 2
- Kotlin: 2
- AngelScript: 1
- Emacs Lisp: 1
- Java: 1
- PHP: 1
- Tcl: 1
- Zig: 1

### Other technology used more than once {#stats-tech}

Engines, frameworks, and services from the Tech field that appear in two or more apps. Most first.

- Claude (to build): 19
- wxPython: 9
- SwiftUI: 8
- .NET Framework: 8
- AI (to build): 6
- AI vision models: 4
- Microsoft Edge: 4
- Claude: 3
- FFmpeg: 3
- Hyper-V: 3
- WPF: 3
- wxDragon: 3
- yt-dlp: 3
- .NET 10: 3
- .NET Windows Forms: 3
- AI-assisted development (to build): 2
- ARIA: 2
- ChatGPT (to build): 2
- Chrome DevTools Protocol: 2
- ElevenLabs AI: 2
- Markdown agent files: 2
- Microsoft Office: 2
- Node.js: 2
- Progressive web app: 2
- Tolk: 2

### Where the apps are available {#stats-source}

Counted by each app's main link. GitHub links usually mean the source code is public.

- GitHub: 124
- Developer website: 102
- App Store: 18
- NVDA Community Add-ons: 2
- Website: 2
- Google Play: 1
- Microsoft Store: 1
- TestFlight beta: 1

### Most apps by one developer {#stats-developers}

Developers with three or more apps here, most first.

- [Doug Lee](#by-dev-dlee): 47
- [Andre "Onj" Louis](#by-dev-louis): 28
- [Jeff Bishop](#by-dev-bishop): 18
- [Kelly Ford](#by-dev-ford): 15
- [Jamal Mazrui](#by-dev-mazrui): 12
- [Quin Gillespie](#by-dev-gillespie): 9
- [Taylor Arndt](#by-dev-arndt): 8
- [Brandon Bracey](#by-dev-bracey): 7
- [Andrea Dessolis](#by-dev-dessolis): 7
- [Tony Gebhard](#by-dev-gebhard): 7
- [James "Jamie" Teh](#by-dev-teh): 6
- [Michael Doise](#by-dev-doise): 5
- [Ahmed Samy El-khouly](#by-dev-samy): 5
- [Joseph Lee](#by-dev-jlee): 4
- [Luke Leiby](#by-dev-leiby): 4
- [Tony Malykh](#by-dev-malykh): 4
- [Christopher "Q" Toth](#by-dev-toth): 4
- [Kamal Yaser](#by-dev-yaser): 4
- [Dash](#by-dev-dash): 3
- [Brian Hartgen](#by-dev-hartgen): 3
- [André Polykanine](#by-dev-polykanine): 3

## 0-9 {#letter-0-9}

### [2htm][app-2htm] {#app-2htm}

Converts Word, Excel, PowerPoint, PDF, and Markdown files to clean HTML or plain text that keeps the headings, lists, tables, and reading order a screen reader needs.

- Available from: GitHub, with an [installer][app-2htm-setup]
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Claude (to build), Microsoft Office, .NET Framework

### [3CX JAWS Scripts][dlee-3cx] {#dlee-3cx}

JAWS scripts for the 3CX telephony app.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## A {#letter-a}

### [ACB Link][acb-link] {#acb-link}

The American Council of the Blind's official app for its news, media, and community content.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Michael Doise][dev-doise]
- Platform: Android, iOS

### [AccDC API][accdc] {#accdc}

A JavaScript engine that renders dynamic web content with accessibility built in for screen reader and keyboard users.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Bryan Garaventa][dev-garaventa]
- Platform: Web
- Tech: ARIA, JavaScript

### [AccDC Technical Style Guide][tsg] {#tsg}

A library of tested, accessible interface widget patterns with practical ARIA design guidance.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Bryan Garaventa][dev-garaventa]
- Platform: Web
- Tech: ARIA, CSS, HTML, JavaScript

### [Accessibility Agents][accessibility-agents] {#accessibility-agents}

A community-built set of AI agents that review web code, Office documents, PDFs, and Markdown against WCAG 2.2 AA so AI coding tools stop producing inaccessible results.

- Available from: GitHub
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developers: [Taylor Arndt][dev-arndt] and [Jeff Bishop][dev-bishop]
- Platform: Claude Code, Codex CLI, Gemini CLI, GitHub Copilot
- Tech: Markdown agent files, Node.js

### [Accessible Live Captions][accessible-live-captions] {#accessible-live-captions}

Captions anything a Windows computer can hear, such as a meeting, a video, or one chosen app, in a transcript a screen reader user can follow and review.

- Available from: GitHub
- Category: [Communication](#category-communication)
- Developer: [Kelly Ford][dev-ford]
- Platform: Windows
- Tech: Windows on-device AI speech recognition (NPU)

### [AccessiMind OS][accessimind-os] {#accessimind-os}

A Debian Linux desktop you can work by ear and keyboard, with a spoken startup menu and its own screen reader, run from a USB drive or inside Windows.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Sarper Arıkan][dev-arikan]
- Platform: Linux, Windows
- Tech: Debian, Linda, MATE, NVDA

### [AccessKit][accesskit] {#accesskit}

A cross-platform library that connects user interface toolkits to the accessibility interfaces of Windows, macOS, and Linux.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Matt Campbell][dev-campbell]
- Platform: Linux, macOS, Windows
- Tech: Rust

### [AccessTerm][accessterm] {#accessterm}

An accessible terminal client for the Mac, made for using command-line tools such as Claude Code with VoiceOver: commands go in a command view, and output can be read line by line in a transcript, with keys to move between and copy each command's output.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Allison Meloy][dev-meloy]
- Platform: macOS
- Tech: AI (to build), Swift

### [Add-on Updater][addon-updater] {#addon-updater}

Keeps other NVDA add-ons up to date.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Joseph Lee][dev-jlee]
- Platform: NVDA
- Tech: Python

### [Adobe Connect JAWS Scripts][dlee-adobeconnect] {#dlee-adobeconnect}

JAWS scripts for the Adobe Connect meeting platform.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [AI Content Describer][ai-content-describer] {#ai-content-describer}

Uses AI to describe images and other on-screen content to NVDA users.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Carter Temm][dev-temm]
- Platform: NVDA
- Tech: AI vision models, Python

### [Alexa JAWS Scripts][dlee-alexa] {#dlee-alexa}

JAWS scripts for the Amazon Alexa app for Windows 10.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [AllToMidi][alltomidi] {#alltomidi}

Recovers song files from old versions of the Cubase music program as standard MIDI files, keeping track names, notes, timing, and tempo.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows

### [American Explorer][american-explorer] {#american-explorer}

A free audio guide to the fifty US states, the District of Columbia, and five territories, with browsing by region, a quiz on capitals and nicknames, and a tool to compare any two.

- Available from: Developer website
- Category: [Education and training](#category-education-and-training)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: Windows
- Tech: Windows speech (SAPI)

### [Anova Oven Bridge][anova-oven-bridge] {#anova-oven-bridge}

An unofficial open-source tool that runs an Anova Precision Oven 2.0 from a terminal, a script, Home Assistant or an AI assistant, answering every command with one line of text saying what the oven confirmed.

- Available from: GitHub
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Sina Bahram][dev-bahram]
- Platform: Linux, macOS, Windows
- Tech: JavaScript, Node.js, Python

### [Apollo II for NVDA][apollo-ii-nvda] {#apollo-ii-nvda}

Brings local UK English speech to NVDA, either as the original Apollo II Reborn voice or calibrated against a Dolphin Juno, with tone controls and optional commands inside the text.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA

### [App2Clap][app2clap] {#app2clap}

Three CLAP plug-ins for Windows that capture audio from a chosen application or device into an audio workstation, or send audio out to a chosen device.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [James "Jamie" Teh][dev-teh]
- Platform: Windows
- Tech: C++, CLAP

### [ART (Accessibility Reporting Tool)][art] {#art}

A local-first, keyboard-friendly workspace for recording accessibility findings against WCAG and exporting reports to Word, Excel, PDF, and HTML.

- Available from: GitHub
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developer: [Tristen Breitenfeldt][dev-breitenfeldt]
- Platform: Web
- Tech: AI-assisted development (to build)

### [Audible JAWS Scripts][dlee-audible] {#dlee-audible}

JAWS scripts for the Audible app for Windows 10.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Audio Switcher][audio-switcher] {#audio-switcher}

Changes your Windows speaker or microphone with one key from anywhere, and can switch a whole set of devices at once.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Kamal Yaser][dev-yaser]
- Platform: NVDA
- Tech: Python

### [audio-demo and sr-test][audio-demo] {#audio-demo}

Claude Code skills that make a spoken audio demo of a Windows app, with AI hosts between real screen reader recordings, and check an app's NVDA or Narrator speech against what each key press should say.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Kelly Ford][dev-ford]
- Platform: Claude Code, Windows
- Tech: Claude (to build), Hyper-V, Kokoro, PowerShell, Python

### [Audiom][audiom] {#audiom}

A digital map viewer and editor that presents maps in sound and text as well as visually, so blind people can explore them on their own.

- Available from: Website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developers: [Brandon Biggs][dev-biggs] and [Christopher "Q" Toth][dev-toth]
- Platform: Web
- Tech: Web component, JavaScript

### [Audir (Audio Director Manager)][dlee-audir] {#dlee-audir}

Creates, launches and manages the programs that direct or repeat audio among devices and files, chiefly Virtual Audio Cable and SoX; formerly called Vacro.

- Available from: Doug Lee's website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Doug Lee][dev-dlee]
- Platform: Windows
- Tech: Python

### [AVM (Accessible Virtual Machine)][avm] {#avm}

Installs and runs Windows 11 virtual machines on an Apple Silicon Mac entirely through VoiceOver, with no sighted help at any step, and speaks a specific, useful message for every failure.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Allison Meloy][dev-meloy]
- Platform: macOS
- Tech: AI (to build), Swift, SwiftUI

### [AxSGrease][axsgrease] {#axsgrease}

User scripts that fix accessibility problems on particular websites, such as Bugzilla, GitHub and Google Docs, through a browser's user script manager.

- Available from: GitHub
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developer: [James "Jamie" Teh][dev-teh]
- Platform: Web
- Tech: JavaScript, user scripts

## B {#letter-b}

### [Backtalk][backtalk] {#backtalk}

An Android screen reader built from Google's TalkBack, with the same gestures and menus, quicker speech, and more settings under your control.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Android
- Tech: TalkBack

### [BatCon][batcon] {#batcon}

Converts many files at once between formats -- PDF to Markdown, Word to web page, Markdown to Word or PowerPoint, an inix table to Excel -- with the same conversions as the other Homer Tools, and with optional OCR and transcription on your own computer.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: AI (to build), C#

### [Binclusive Content Studio][binclusive-content-studio] {#binclusive-content-studio}

A web app that makes audio-described versions of YouTube videos or your own video files, lets you ask about moments in a video, edit the descriptions, and export the result.

- Available from: Website
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Atakan Nalbant][dev-nalbant]
- Platform: Web
- Tech: Web app, AI

### [BlindFB][blindfb] {#blindfb}

A screen-reader-friendly Facebook and Messenger client, still in beta, for reading the feed and notifications, posting, and chatting through native controls instead of the Facebook website.

- Available from: GitHub
- Category: [Communication](#category-communication)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: Linux, macOS, Windows
- Tech: AI (to build), Rust, wxDragon

### [BlindPilot for Android][blindpilot-android] {#blindpilot-android}

A native AI chat app built around TalkBack that connects to many cloud AI services, with screen reader actions on every message and conversation.

- Available from: GitHub
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: Android
- Tech: AI chat services

### [BlindRadio][blindradio] {#blindradio}

A free, open-source internet radio player that tunes like an analog dial, playing each station as focus lands on it, with recording, time-shifting and song history, all built for the keyboard and screen reader.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: Linux, macOS, Windows
- Tech: AI (to build)

### [BlindRSS][blindrss] {#blindrss}

A desktop RSS and podcast client that reads feeds, full articles, and YouTube videos, plays and casts audio, and works with hosted feed services, all built for the keyboard and screen reader.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: Linux, macOS, Windows
- Tech: AI (to build), Python, VLC, yt-dlp

### [BlindRSS for Android][blindrss-android] {#blindrss-android}

The Android edition of BlindRSS for TalkBack users, reading full articles a paragraph at a time and playing podcasts in the background with the screen off.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: Android
- Tech: FFmpeg, yt-dlp

### [BlindRSS for iOS][blindrss-ios] {#blindrss-ios}

A VoiceOver-first edition of BlindRSS for iPhone and iPad, installed by sideloading through AltStore.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: iOS
- Tech: Swift, SwiftUI

### [BlindTerm][blindterm] {#blindterm}

A Windows terminal for NVDA and JAWS users that speaks command output and makes full-screen programs, AI coding agents, and text-based MUD games usable.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Brandon Bracey][dev-bracey]
- Platform: Windows
- Tech: .NET 10

### [bookFido][bookfido] {#bookfido}

Builds one catalog of your books across Audible, Bookshare, Goodreads, Kindle, and NLS BARD through your own signed-in Microsoft Edge, with nothing about your accounts leaving the computer.

- Available from: GitHub, with an [installer][bookfido-setup]
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: Claude (to build), Microsoft Edge

### [Bookmark Tree (bmt)][dlee-bmt] {#dlee-bmt}

Combines the bookmarks of several browsers into one filterable tree, and opens a chosen bookmark in the default browser or another, private if wanted.

- Available from: Doug Lee's website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Doug Lee][dev-dlee]
- Platform: Linux, macOS, Windows
- Tech: Python

### [BrailleBlaster][brailleblaster] {#brailleblaster}

A free program for transcribing print documents into well-formatted braille.

- Available from: Developer website
- Category: [Braille and tactile](#category-braille-and-tactile)
- Developer: [John Boyer][dev-boyer]
- Platform: Linux, macOS, Windows
- Tech: Java, Liblouis

### [BrailleKeyboard][braillekeyboard] {#braillekeyboard}

Turns a standard keyboard into a six-key braille keyboard that types Unified English Braille as ordinary text anywhere in Windows.

- Available from: Microsoft Store
- Category: [Braille and tactile](#category-braille-and-tactile)
- Developer: [Nicholas Adams][dev-adams]
- Platform: Windows

### [BrailleR][brailler] {#brailler}

An add-on package for the R statistics language that describes graphs and statistical output in text, so blind users can do statistics with a screen reader or braille display.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Jonathan Godfrey][dev-godfrey]
- Platform: Linux, macOS, Windows
- Tech: R, Python

### [BrowserNav][browsernav] {#browsernav}

Adds fast, structured navigation of web and document content to NVDA.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Tony Malykh][dev-malykh]
- Platform: NVDA
- Tech: Python

### [Budget Tracker][budget-tracker] {#budget-tracker}

A web page for tracking income and expenses, with dates received, due and paid, and a running balance.

- Available from: GitHub, as a live page; its source is in the [repository][budget-tracker-source]
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Elizabeth Huffman][dev-huffman]
- Platform: Web
- Tech: ChatGPT (to build), CSS, HTML, JavaScript

### [BX, the JAWS Toolbox][dlee-bx] {#dlee-bx}

A toolbox of JAWS scripts for examining and working with what JAWS sees in any application.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## C {#letter-c}

### [CAPTCHA Be Gone][captcha-be-gone] {#captcha-be-gone}

A service and browser integration that solves CAPTCHAs accessibly.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Christopher "Q" Toth][dev-toth]
- Platform: Web

### [The Card Place][card-place] {#card-place}

Card games built for screen reader users, playable on the web and on iPhone.

- Available from: GitHub
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Kelly Ford][dev-ford]
- Platform: iOS, Web

### [ClaudeSpeak][claudespeak] {#claudespeak}

Speaks each Claude Code reply aloud through a computer voice or a screen reader as soon as the reply finishes, on Windows and Mac.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Kelly Ford][dev-ford]
- Platform: Claude Code
- Tech: Claude Code hooks, PowerShell, Shell scripts

### [Clipman][clipman] {#clipman}

A clipboard manager that keeps a searchable, organized history for fast keyboard and screen reader use, with optional encrypted sync across devices.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Android, iOS, Linux, macOS, Windows

### [ClipType][cliptype] {#cliptype}

Types what is on your clipboard one key at a time, so text goes into boxes that refuse a paste.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Ahmed Samy El-khouly][dev-samy]
- Platform: Windows

### [Codestats][codestats] {#codestats}

A very fast command-line tool that reports detailed statistics about a codebase across hundreds of programming languages.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Linux, macOS, Windows
- Tech: Rust

## D {#letter-d}

### [Date Parser][date-parser] {#date-parser}

Turns plain-English date expressions, such as counted weekdays or offsets of hours and days, into concrete dates inside NVDA.

- Available from: GitHub
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA
- Tech: Python

### [DbDo][dbdo] {#dbdo}

Manages SQLite, Access, Excel, and other databases from the keyboard as lists you move through cell by cell or with a dot prompt for commands and SQL.

- Available from: GitHub, with an [installer][dbdo-setup]
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Claude (to build), .NET Framework, SQLite

### [Dell Audio JAWS Scripts][dlee-dell] {#dlee-dell}

JAWS scripts for Dell's audio application.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Dell Update and Dell Command Update JAWS Scripts][dlee-dcu] {#dlee-dcu}

JAWS scripts for Dell Update and Dell Command Update.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [DexedAccessible][dexedaccessible] {#dexedaccessible}

An accessible fork of the open-source Dexed synthesizer, a software version of Yamaha's 1980s DX7, made usable with VoiceOver as a standalone program and inside Logic Pro, with downloads for macOS, Windows and Linux, the last two not yet tested.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Jim Homme][dev-homme]
- Platform: Linux, macOS, Windows
- Tech: C++, Claude (to build)

### [DeyesFree][deyesfree] {#deyesfree}

A dice roller for iPhone and Apple Watch whose recorded voice speaks every die and the total, built for blind and low-vision players.

- Available from: App Store
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Harrison Tu][dev-tu]
- Platform: iOS, watchOS
- Tech: Swift, Siri Shortcuts

### [Discord JAWS Scripts][dlee-discord] {#dlee-discord}

JAWS scripts for the Discord chat app.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Dixa JAWS Scripts][dlee-dixa] {#dlee-dixa}

JAWS scripts for the Dixa customer service platform.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Dropbox JAWS Scripts][dlee-dropbox] {#dlee-dropbox}

JAWS scripts for the Dropbox app.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## E {#letter-e}

### [EdSharp][edsharp] {#edsharp}

An editor for text and program code, in use since 2007, that speaks the result of each command.

- Available from: GitHub, with an [installer][edsharp-setup]
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Claude (to build), .NET Framework

### [ElevenLabs Music and Sound FX Generator][elevenlabs-music] {#elevenlabs-music}

An accessible app for making music and sound effects with your own ElevenLabs account, with reusable prompts, editable composition plans and lyrics, and resumable batches.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: macOS, Windows
- Tech: ElevenLabs AI

### [ElevenLabs Speech Generator][elevenlabs-speech] {#elevenlabs-speech}

An accessible app for speech and dialogue, transcription, voice conversion, and automatic dubbing through your own ElevenLabs account.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: macOS, Windows
- Tech: ElevenLabs AI, .NET Framework

### [Emacspeak][emacspeak] {#emacspeak}

The "Complete Audio Desktop," a speech interface built on the Emacs editor.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [T. V. Raman][dev-raman]
- Platform: Linux, macOS
- Tech: Emacs Lisp, Tcl

### [EqualPhoto][equalphoto] {#equalphoto}

A working joke with a point: a Mac photo viewer that hides pictures from sighted people the way image describers often refuse to describe them to blind people.

- Available from: GitHub
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: macOS
- Tech: Swift

### [evvdroid][evvdroid] {#evvdroid}

Brings the Eloquence text-to-speech voice to Android phones and Wear OS watches.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Android, Wear OS
- Tech: Kotlin

### [extCheck][extcheck] {#extcheck}

Checks Word, Excel, PowerPoint, and Markdown files, a whole folder at a time, against rules from the Microsoft Office Accessibility Checker and WCAG.

- Available from: GitHub, with an [installer][extcheck-setup]
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Claude (to build), Microsoft Office, .NET Framework

## F {#letter-f}

### [Fanfic Downloader][fanfic-downloader] {#fanfic-downloader}

Downloads stories from Archive of Our Own, FanFiction.net, and FictionPress as cleaned EPUB books, retrying failed stories and handling duplicates.

- Available from: GitHub
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows
- Tech: FanFicFare

### [FastRead][fastread] {#fastread}

Makes NVDA speak frequently changing text at once, such as meters, progress text, and terminal output, with watchers for pinned values.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA
- Tech: Python

### [Fedra][fedra] {#fedra}

A light, fast Mastodon client designed to be fully usable with screen readers and the keyboard.

- Available from: GitHub
- Category: [Communication](#category-communication)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Windows
- Tech: Rust, wxDragon

### [FileDentify][filedentify] {#filedentify}

Identifies unknown files from their contents, with signatures, hashes, readable text, and metadata, in a keyboard-first window or from the command line.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows
- Tech: libmagic

### [FileDir][filedir] {#filedir}

Manages files and folders by typed command rather than by mouse, in use since 2006.

- Available from: GitHub, with an [installer][filedir-setup]
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Claude (to build), .NET Framework

### [FM-DX Servers Lister][fmdx-servers-lister] {#fmdx-servers-lister}

Lists public FM-DX radio receivers by country, with search and favorites, replacing a map that screen readers cannot use.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Dash][dev-dash]
- Platform: Windows

### [FRAME PDF Studio][frame-pdf-studio] {#frame-pdf-studio}

Lets you fix an inaccessible PDF yourself, in the browser, adding headings, table tags, a sensible reading order and fillable form fields, with no AI in the loop and nothing leaving your computer.

- Available from: GitHub
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developer: [Tristen Breitenfeldt][dev-breitenfeldt]
- Platform: Web
- Tech: HTML, JavaScript, AI-assisted development (to build)

## G {#letter-g}

### [GHManage][ghmanage] {#ghmanage}

A screen-reader-friendly desktop app for reading and managing GitHub issues, pull requests, branches, releases, workflows, labels, and Pages.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Kelly Ford][dev-ford]
- Platform: macOS, Windows
- Tech: GitHub CLI, Python, wxPython

### [GitHub Downloader][github-downloader] {#github-downloader}

Searches a GitHub repository's releases and downloads their files, several at once, into a folder named for the release.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Gianluca Apollaro][dev-apollaro]
- Platform: Windows
- Tech: AI coding tools (to build), Python, wxPython

### [GLOW Accessibility Toolkit][glow] {#glow}

Audits, fixes, and provides templates for Word, Excel, PowerPoint, Markdown, PDF, and EPUB documents so they meet accessibility guidelines.

- Available from: Developer website
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Web

### [GoldWave JAWS Scripts][dlee-goldwave] {#dlee-goldwave}

JAWS scripts for the GoldWave audio editor, hosted on his site and mostly written by others.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Google Workspace for JAWS][google-workspace-for-jaws] {#google-workspace-for-jaws}

Gives Gmail, Google Calendar, Google Contacts and Google Chat the keys and spoken reading of Outlook, with safe practice lessons that never touch your real mail.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Cory Kadlik][dev-kadlik]
- Platform: JAWS
- Tech: JAWS Script

### [GoTalker][gotalker] {#gotalker}

A talking phrasebook for the Apple Watch that speaks more than 1,000 travel words and phrases in other languages, offline.

- Available from: App Store
- Category: [Communication](#category-communication)
- Developer: [Harrison Tu][dev-tu]
- Platform: watchOS
- Tech: Swift

### [Gram Access][gram-access] {#gram-access}

Brings Telegram's chats, groups, channels, calls and voice message transcripts into one Windows program made for NVDA and JAWS, in English, Italian and Spanish.

- Available from: Developer website
- Category: [Communication](#category-communication)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [Graphiti][graphiti] {#graphiti}

A refreshable tactile graphics display that presents braille and images on a field of moving pins.

- Available from: Developer website
- Category: [Braille and tactile](#category-braille-and-tactile)
- Developer: [Ken Perry][dev-perry]
- Platform: Hardware

## H {#letter-h}

### [Harmonic Thread][harmonic-thread] {#harmonic-thread}

A software synthesizer with keys, basses, chords and drum kits, used as a plug-in inside music programs.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: macOS, Windows

### [Hayaemon JAWS Scripts][dlee-hayaemon] {#dlee-hayaemon}

JAWS scripts for the Hayaemon audio player.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [HDX Recorder][hdx-recorder] {#hdx-recorder}

Records audio and video, and runs a radio broadcast from a control room with a mixer and effects.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [HDX Video Edit][hdx-video-edit] {#hdx-video-edit}

An accessible video editor with titles, music and effects, which also makes vertical Shorts and YouTube chapters.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [HDX VM][hdx-vm] {#hdx-vm}

Works the Voicemeeter audio mixer accessibly, so you can route sound, set volumes and use its channels.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [HearthstoneAccess Patcher][hearthstone-patcher] {#hearthstone-patcher}

Downloads the HearthstoneAccess Community Patch and installs it into Hearthstone, so blind players can set up and update the accessible version of the card game on their own, then offers to put the patch's changelog on the desktop.

- Available from: GitHub
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Luke Leiby][dev-leiby]
- Platform: Windows
- Tech: C#, .NET 10, .NET Windows Forms

### [HomerDev][homerdev] {#homerdev}

The Homer Development Kit of shared classes, app templates, and build and release scripts that every Homer Tool is built on.

- Available from: GitHub, with a [zip download][homerdev-zip]
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Claude (to build), Inno Setup, Python

### [HomerScribe][homerscribe] {#homerscribe}

Describes video and transcribes audio with AI models running on your own computer, returning a copy of the film with description mixed into its sound.

- Available from: GitHub, with an [installer][homerscribe-setup]
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: Claude (to build), FFmpeg, Ollama vision models, Whisper speech models (whisper.cpp)

### [HomerView][homerview] {#homerview}

Asks Microsoft Edge directly what is on a page, reporting headings, links, accessibility problems, and the main article without the clutter, with JAWS support in progress.

- Available from: GitHub, with an [installer][homerview-setup]
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: NVDA
- Tech: Chrome DevTools Protocol, Claude (to build), Microsoft Edge, Python

### [Hyper-V Manage][hyperv-manage] {#hyperv-manage}

Creates and manages Hyper-V virtual machines and can picture a machine's screen with a text description from its accessibility tree, so a screen reader user can tell what it shows.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Kelly Ford][dev-ford]
- Platform: Windows
- Tech: Claude (to build), Hyper-V, PowerShell

## I {#letter-i}

### [iaxRpt JAWS Scripts][dlee-iaxrpt] {#dlee-iaxrpt}

JAWS scripts for iaxRpt, the AllStar link client, first written by Frank Ibarra and now maintained by Doug Lee.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Image Description Toolkit][image-description-toolkit] {#image-description-toolkit}

Describes whole folders of images with a choice of local or online AI vision models and includes a screen-reader-friendly chat client.

- Available from: GitHub
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Kelly Ford][dev-ford]
- Platform: macOS, Windows
- Tech: Apple Intelligence, Claude, Ollama, OpenAI models, Python

### [IndentNav][indentnav] {#indentnav}

Moves through code and other text by indentation level, jumping to sibling, parent, and child lines.

- Available from: NVDA Community Add-ons
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Tony Malykh][dev-malykh]
- Platform: NVDA
- Tech: Python

### [Instant Access][instant-access] {#instant-access}

Gives NVDA one key that opens your own private keyboard, where a single letter opens a program, folder or website, or runs a chain of steps.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Kamal Yaser][dev-yaser]
- Platform: NVDA
- Tech: Python

### [Instant Timer][instant-timer] {#instant-timer}

Adds five preset countdown timers, a quick timer and a stopwatch to NVDA, with a chime and spoken alert when time is up.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Kamal Yaser][dev-yaser]
- Platform: NVDA
- Tech: Python

### [Intersector][intersector] {#intersector}

Announces nearby and upcoming street intersections, with their distance and direction, as a blind traveler walks or rides, with an Apple Watch companion.

- Available from: App Store
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Marco Salsiccia][dev-salsiccia]
- Platform: iOS

### [Iridium][iridium] {#iridium}

A security library for encrypting data, hashing passwords, and managing secure tokens.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [André Polykanine][dev-polykanine]
- Platform: Web
- Tech: Composer, PHP

## J {#letter-j}

### [J-Say][jsay] {#jsay}

Links JAWS with Dragon speech recognition so a blind person can control the computer and dictate entirely by voice.

- Available from: Developer website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Brian Hartgen][dev-hartgen]
- Platform: JAWS
- Tech: Dragon speech recognition, JAWS scripts

### [JAWS][jaws] {#jaws}

Job Access With Speech, the long-standing and widely used commercial screen reader for Windows.

- Available from: Developer website
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developers: [Glen Gordon][dev-gordon] and [Ted Henter][dev-henter]
- Platform: Windows

### [JAWS Alert Manager (JAM)][dlee-jam] {#dlee-jam}

JAWS scripts for saving, silencing at will and reviewing Windows and application alerts, with a way to examine websites without running their code.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [JGauge][dlee-jgauge] {#dlee-jgauge}

JAWS scripts that report progress bar changes with sounds, for JAWS 12 and later.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [jKey][jkey] {#jkey}

An iPhone and iPad keyboard that groups its letters into five clusters, so people who find small keys hard to hit can type with fewer mistakes, with VoiceOver support and word prediction.

- Available from: App Store
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jamie Wallace][dev-wallace]
- Platform: iOS
- Tech: SwiftUI, UIKit

## L {#letter-l}

### [Leasey][leasey] {#leasey}

A suite of JAWS scripts that simplifies common Windows tasks for users of all experience levels.

- Available from: Developer website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Brian Hartgen][dev-hartgen]
- Platform: JAWS
- Tech: JAWS scripts

### [Liblouis][liblouis] {#liblouis}

The open-source braille translator and back-translator behind the braille output of NVDA, Orca, and many commercial tools.

- Available from: GitHub
- Category: [Braille and tactile](#category-braille-and-tactile)
- Developer: [John Boyer][dev-boyer]
- Platform: Linux, macOS, Windows
- Tech: C

### [ListTbl][dlee-listtbl] {#dlee-listtbl}

JAWS scripts that bring the table navigation commands to list view controls in any application, so a column can be scanned without the JAWS cursor.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Lumin][lumin] {#lumin}

Manages email by voice on iPhone, finding, reading, summarizing and answering messages, designed to work alongside VoiceOver.

- Available from: App Store
- Category: [Communication](#category-communication)
- Developer: [Sriram Ganesh][dev-ganesh]
- Platform: iOS
- Tech: AI language models

### [LWorks Audio Games][lworks] {#lworks}

A catalog of fully accessible audio games, including LWorks Arcade, Pigeon Panic, and Super Egg Hunt Plus.

- Available from: Developer website
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Liam Erven][dev-erven]
- Platform: Web, Windows

## M {#letter-m}

### [MacDirStat][macdirstat] {#macdirstat}

A small disk-usage app for the Mac, in the spirit of WinDirStat, that scans a drive and lists everything on it in a tree sorted by size, working well with VoiceOver.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: macOS
- Tech: Swift, SwiftUI

### [MicroSIP JAWS Scripts][dlee-microsip] {#dlee-microsip}

JAWS scripts for the MicroSIP softphone.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Microsoft Teams JAWS Scripts][dlee-teams] {#dlee-teams}

JAWS scripts for Microsoft Teams.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [MidiCleaner][midicleaner] {#midicleaner}

Cleans up MIDI files in an accessible window or from the command line.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows
- Tech: .NET Windows Forms

### [MidiToMove][miditomove] {#miditomove}

Converts standard MIDI files into Ableton Move and Ableton Note sets, keeping tempo, track names, notes, and note lengths.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows

### [Mini Load][mini-load] {#mini-load}

A light, keyboard-friendly downloader for media from popular sites.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Dash][dev-dash]
- Platform: Windows
- Tech: C#, FFmpeg, yt-dlp

### [Minuter][minuter] {#minuter}

Gives NVDA users optional time cues while they work, such as second ticks, minute chimes, and spoken seconds.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA
- Tech: Python

### [MoveToMidi][movetomidi] {#movetomidi}

Converts Ableton Move and Ableton Note sets into standard MIDI files, keeping notes, velocities, tempo, time signature, and track names.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows
- Tech: .NET Windows Forms

### [Movies and TV JAWS Scripts][dlee-mtv] {#dlee-mtv}

JAWS scripts for the Movies and TV app for Windows 10.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [MuseScore Scripts][dlee-musescore] {#dlee-musescore}

JAWS scripts for the MuseScore music notation program.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## N {#letter-n}

### [naqlink][naqlink] {#naqlink}

Turns one computer into a small file server, so a phone, tablet or TV on the same network can fetch and send files with only a web browser.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Ahmed Samy El-khouly][dev-samy]
- Platform: Windows
- Tech: Python

### [Native Serials][native-serials] {#native-serials}

Reports which Native Instruments music products and serial numbers are on a computer, reading locally and changing nothing.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: macOS, Windows

### [Navigation Sounds][navigation-sounds] {#navigation-sounds}

Plays a sound for each kind of element and its state, so you can skim a page or a program by ear without hearing every word.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Ahmed Samy El-khouly][dev-samy]
- Platform: NVDA
- Tech: Python

### [NetLogger JAWS Scripts][dlee-netlogger] {#dlee-netlogger}

JAWS scripts for NetLogger, the amateur radio net logging program.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [News Fusion][news-fusion] {#news-fusion}

A UK-focused news feed reader for NVDA with a fast tree of headlines and clean article text where available.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA
- Tech: Python

### [NFB 2026 Convention Web App][nfb26] {#nfb26}

An accessible web app for people attending the 2026 National Federation of the Blind national convention in Austin, Texas.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [J.J. Meddaugh][dev-meddaugh]
- Platform: Web

### [NVDA][nvda] {#nvda}

NonVisual Desktop Access, the free, open-source screen reader for Windows.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developers: [Michael "Mick" Curran][dev-curran] and [James "Jamie" Teh][dev-teh]
- Platform: Windows
- Tech: C++, Python

### [NVDA Add-ons by Derek Riemer][riemer-addons] {#riemer-addons}

Roughly two dozen add-ons that extend NVDA.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Derek Riemer][dev-riemer]
- Platform: NVDA
- Tech: Python

### [NVDA Coach][nvda-coach] {#nvda-coach}

Teaches NVDA commands from inside NVDA through 45 guided, hands-on lessons with spoken instructions and built-in practice pages.

- Available from: GitHub
- Category: [Education and training](#category-education-and-training)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: NVDA
- Tech: Claude (to build), Python

### [NVDA Composer][nvda-composer] {#nvda-composer}

A keyboard-first music sketchpad for NVDA, with note entry, playback, and saving, plus a separate web version for people without NVDA.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA, Web
- Tech: Python

### [NVDA Remote][nvda-remote] {#nvda-remote}

Controls another computer with NVDA, and became part of NVDA itself in 2025.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developers: [Tyler Spivey][dev-spivey] and [Christopher "Q" Toth][dev-toth]
- Platform: NVDA
- Tech: Python

### [NVDA Sync][nvda-sync] {#nvda-sync}

A portable Windows utility that copies chosen NVDA configuration parts from one main NVDA folder to as many as five installed or portable copies.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows

### [NVGT][nvgt] {#nvgt}

The NonVisual Gaming Toolkit, a cross-platform engine and scripting environment for building audio games.

- Available from: GitHub
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Sam Tupy][dev-tupy]
- Platform: Linux, macOS, Windows
- Tech: AngelScript, C++

### [nvgt-bridge][nvgt-bridge] {#nvgt-bridge}

Gives NVGT audio games direct touch control on Android while TalkBack keeps handling menus, dialogs, and the keyboard.

- Available from: GitHub
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Android
- Tech: Kotlin

## O {#letter-o}

### [OpenGD77CPS JAWS Scripts][dlee-dmr] {#dlee-dmr}

JAWS scripts for OpenGD77CPS and compatible radio programming software, for blind ham radio operators.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [OSARA][osara] {#osara}

Makes the REAPER digital audio workstation accessible to screen reader users on Windows and macOS.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [James "Jamie" Teh][dev-teh]
- Platform: REAPER
- Tech: C++

## P {#letter-p}

### [Paper Secretary][paper-secretary] {#paper-secretary}

Reads paper mail and digital bills aloud on the iPhone, telling who sent each piece, what it is, what is owed and when, and remembers it for later questions, with an add-on that fills and signs forms by voice.

- Available from: App Store
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [VaShaun Jones][dev-jones-vashaun]
- Platform: iOS
- Tech: Swift, on-device AI

### [Paperback][paperback] {#paperback}

A fast document and e-book reader that opens EPUB, PDF, MOBI, audiobooks, and many other formats and moves by headings, pages, links, and tables.

- Available from: Developer website
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Android, Linux, macOS, Windows
- Tech: MathCAT, Rust, wxDragon

### [Parallels Manager][parallels-manager] {#parallels-manager}

A Mac app for managing Parallels Desktop virtual machines with VoiceOver and the keyboard, and for making new Windows 11 and Ubuntu machines with no installer questions.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Kelly Ford][dev-ford]
- Platform: macOS
- Tech: Claude (to build), Swift, SwiftUI

### [PCloud Access][pcloud-access] {#pcloud-access}

Manages your pCloud files, folders, transfers and shared links in an accessible Windows program.

- Available from: Developer website
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [Perspective Intelligence][perspective-intelligence] {#perspective-intelligence}

A private AI assistant that chats, transcribes audio, and recognizes text in images, all on the device.

- Available from: Developer website
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Michael Doise][dev-doise]
- Platform: iOS, macOS
- Tech: On-device AI

### [Perspective Meetings][perspective-meetings] {#perspective-meetings}

Keeps video meeting links from Zoom, FaceTime, Google Meet and Microsoft Teams under names you choose, in folders, ready to find, to join by Siri and to sync through your own iCloud account.

- Available from: App Store
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developers: [Michael Doise][dev-doise] and [Taylor Arndt][dev-arndt]
- Platform: iOS, macOS

### [Perspective Meetings for Windows][perspective-meetings-for-windows] {#perspective-meetings-for-windows}

Brings meeting links, a local calendar, and iCloud calendars and contacts together in one keyboard-first program, which reads first and acts only when you press a key to act.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows
- Tech: Python, wxPython

### [PetalFeed][petalfeed] {#petalfeed}

A garden-themed RSS reader built for VoiceOver that follows blogs, Mastodon, Bluesky and YouTube, reads articles aloud one after another, and can summarize them on the device.

- Available from: App Store
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Jamie Wallace][dev-wallace]
- Platform: iOS, macOS

### [Phonon][phonon] {#phonon}

A free app that brings 102 offline neural voices in five languages to VoiceOver on iPhone and iPad, with speech made on the device and no account or server.

- Available from: App Store
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: iOS
- Tech: Gradium Phonon speech model

### [PlanCake][plancake] {#plancake}

A Markdown reader for reviewing the long plans written by AI coding tools, with notes stored inside the file itself.

- Available from: Developer website
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [André Polykanine][dev-polykanine]
- Platform: Windows

### [podHarvest][podharvest] {#podharvest}

Saves podcast episodes as readable files and transcribes their audio on your own computer, with no cloud services.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows
- Tech: Python, wxPython

### [PortableApps Sync][portableapps-sync] {#portableapps-sync}

Keeps the apps in several PortableApps installations aligned, finding the most recently updated copy, previewing changes, and syncing after updates finish.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows

### [The Prompt Vault][prompt-vault] {#prompt-vault}

A free system-tray library of more than 500 AI prompts, each with a plain-language description and labeled edit fields for its blanks, ready to copy into a chatbot.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: Windows

### [Prose 2000][prose-2000] {#prose-2000}

Brings the vintage Telesensory Systems Prose 2000 speech synthesizer to modern NVDA by running its original firmware in an isolated host.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA

### [PureLink][purelink] {#purelink}

Watches your clipboard and cleans the links you copy, removing tracking codes before you share them.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Ahmed Samy El-khouly][dev-samy]
- Platform: Linux, macOS, Windows
- Tech: Rust

## Q {#letter-q}

### [QRead][qread] {#qread}

An accessible reader for documents and books.

- Available from: Developer website
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Christopher "Q" Toth][dev-toth]
- Platform: Windows

### [QuickCalc][quickcalc] {#quickcalc}

An experimental Windows calculator built for JAWS, NVDA and Narrator first: type a whole calculation, press Enter, and hear the answer without focus moving.

- Available from: GitHub
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Kelly Ford][dev-ford]
- Platform: Windows
- Tech: C#, .NET 10, WPF

### [QuickMail][quickmail] {#quickmail}

A screen-reader-friendly email client for IMAP servers, with conversations, flags, attachments, and shared mailboxes.

- Available from: GitHub
- Category: [Communication](#category-communication)
- Developer: [Kelly Ford][dev-ford]
- Platform: Windows
- Tech: .NET 8, WebView2, WPF

### [Quill][quill] {#quill}

A screen-reader-first writing environment that reads and writes nearly every document format, from Word, EPUB, and PDF to braille files and DAISY talking books.

- Available from: GitHub
- Category: [Documents and reading](#category-documents-and-reading)
- Developers: [Jeff Bishop][dev-bishop] and [Taylor Arndt][dev-arndt]
- Platform: macOS, Windows
- Tech: Local AI model

### [Quill Cast][quill-cast] {#quill-cast}

A podcast player for Windows made by a blind developer for listening with a screen reader, where every episode is a row that reads as a whole sentence and every command has a key.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Converter][quill-converter] {#quill-converter}

Converts audio and video files from one format to another on your own computer, built for screen reader users.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill GitHub][quill-github] {#quill-github}

A GitHub workbench for Windows built for screen reader users, with a navigator tree, item lists, details and properties, for issues, pull requests, code and discussions, inside QUILL or as an app of its own.

- Available from: Developer website
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Inkwell][quill-inkwell] {#quill-inkwell}

Expands abbreviations in every Windows program: type a short word, press Space, and it becomes a saved phrase, address, signature or template, from the same library QUILL's editor uses.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Lite][quill-lite] {#quill-lite}

A small text editor that speaks the result of each command, with optional AI help, picture description, and dictation that stays on your computer.

- Available from: Developer website
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows
- Tech: AI service (OpenAI)

### [Quill Media Player][quill-media-player] {#quill-media-player}

An audiobook and media player for screen reader and braille display users, run from the keyboard with everything important spoken, inside QUILL or as an app of its own.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Radio][quill-radio] {#quill-radio}

A screen-reader-first internet radio player for every ACB Media stream plus tens of thousands of stations worldwide.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Scan][quill-scan] {#quill-scan}

Scans pages from a flatbed scanner, a camera, a phone over Wi-Fi, or existing pictures and PDFs, and reads them with a screen reader, with text recognition on your own computer and optional AI picture descriptions.

- Available from: Developer website
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows
- Tech: RapidOCR, Tesseract, Windows OCR

### [Quill Studio][quill-studio] {#quill-studio}

Audiobook and audio production designed the way a screen reader user would design it, from a small home window with menus and keys for every step.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Transcribe][quill-transcribe] {#quill-transcribe}

Types what you say into the program you are using, such as Outlook, a browser form, Notepad or Word, with the same speech models and dictation commands as QUILL and QUILL Lite.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [Quill Weather][quill-weather] {#quill-weather}

A weather companion that reads current conditions and forecasts and watches saved places for official alerts, with keyboard, speech, and braille support.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [QuillPress][quillpress] {#quillpress}

A WordPress workbench for Windows built for screen reader users: connect a site, write and publish posts and pages, and manage media, comments, forms and plugin content, inside QUILL or as an app of its own.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

### [QuillVille][quillville] {#quillville}

Finds, installs, opens and updates the QUILL family of apps from one list, by the task you describe or the app's name, with the family's news and tips.

- Available from: Developer website
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Jeff Bishop][dev-bishop]
- Platform: Windows

## R {#letter-r}

### [RABBIT][rabbit] {#rabbit}

Sets up an accessible REAPER in a few steps, installing and updating REAPER, OSARA, SWS, ReaPack, and related extensions so a screen reader user need not hunt through download pages.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Toni Barth][dev-barth]
- Platform: macOS, Windows
- Tech: Rust

### [Ramblio][ramblio] {#ramblio}

An audio-first social network where members post short voice recordings, talk live in hangouts, gather in communities, and play games by ear.

- Available from: App Store
- Category: [Communication](#category-communication)
- Developer: [Joshua Stirland][dev-stirland]
- Platform: iOS, macOS, Web, Windows

### [Ramblio Scripts][dlee-ramblio] {#dlee-ramblio}

Scripts for the Ramblio social media platform that make audio posts quicker to skim.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [ReaKontrol][reakontrol] {#reakontrol}

A REAPER extension that integrates Native Instruments Komplete Kontrol keyboards with REAPER and reports their changes to screen reader users.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [James "Jamie" Teh][dev-teh]
- Platform: REAPER
- Tech: C++

### [Remote Incident Manager][rim] {#rim}

An accessible remote support and remote desktop tool.

- Available from: Developer website
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Matt Campbell][dev-campbell]
- Platform: macOS, Windows

### [Resource Monitor][resource-monitor] {#resource-monitor}

Speaks processor load, memory use, battery, drive space, and system uptime on request.

- Available from: NVDA Community Add-ons
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Joseph Lee][dev-jlee]
- Platform: NVDA
- Tech: Python

### [ReVision Fitness][revision-fitness] {#revision-fitness}

An audio fitness program whose exercises and workouts are described for blind and low-vision users with clock-face directions.

- Available from: Google Play
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Tyler Merren][dev-merren]
- Platform: Android, iOS

### [Rig Manager JAWS Scripts][dlee-rig] {#dlee-rig}

JAWS scripts for the Rig Manager amateur radio software.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [RS Games Scripts][dlee-rsgames] {#dlee-rsgames}

Scripts for RS Games that shorten messages, add keystrokes and resolve focus issues.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [RSS Quick][rss-quick] {#rss-quick}

A fast RSS reader built for screen readers, braille displays, and the keyboard, with a tree of feed folders, OPML import, and articles that open in your own browser.

- Available from: GitHub
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Kelly Ford][dev-ford]
- Platform: iOS, macOS, Windows
- Tech: Claude (to build), Swift, SwiftUI

### [RT Systems RadioEngine JAWS Scripts][dlee-radioengine] {#dlee-radioengine}

JAWS scripts for RT Systems RadioEngine radio programming software, first published by Joseph Stephen and now maintained by Doug Lee.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## S {#letter-s}

### [Samsung Galaxy Voices][samsung-galaxy-voices] {#samsung-galaxy-voices}

Lets NVDA speak with downloadable Samsung Galaxy voices, managed from an accessible settings panel, with signed updates.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA

### [Samsung TV Voices][samsung-tv-voices] {#samsung-tv-voices}

Lets NVDA speak with downloadable Samsung TV voices, managed from an accessible settings panel with background downloads and signed updates.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA

### [ScanMaster][scanmaster] {#scanmaster}

A word processor, scanner and OCR studio, document reader and audiobook maker for Windows, built from the start for screen readers and the keyboard.

- Available from: GitHub
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Deenadayalan Moodley][dev-moodley]
- Platform: Windows
- Tech: C#, WPF, Rust, AI assistant

### [scrfix][dlee-scrfix] {#dlee-scrfix}

A small C program that lets screen(1) run under the Windows Subsystem for Linux, version 1, without root.

- Available from: Doug Lee's website
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Doug Lee][dev-dlee]
- Platform: Linux
- Tech: C

### [ScribeMe][scribeme] {#scribeme}

An AI assistant that makes documents and images accessible and describes surroundings in real time.

- Available from: App Store
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Mark Morad][dev-morad]
- Platform: iOS
- Tech: AI vision models, Meta AI glasses

### [Seeing AI][seeing-ai] {#seeing-ai}

A free app that narrates the visual world for blind and low-vision users.

- Available from: App Store
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Saqib Shaikh][dev-shaikh]
- Platform: Android, iOS
- Tech: AI vision models

### [Sensor Readout][sensor-readout] {#sensor-readout}

Reports a computer's hardware sensor readings, such as temperatures and fan speeds, to screen reader users.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Windows

### [SentenceNav][sentencenav] {#sentencenav}

Lets NVDA users read text sentence by sentence rather than by paragraph or word.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Tony Malykh][dev-malykh]
- Platform: NVDA
- Tech: Python

### [SIC! (Simple Image Converter)][sic] {#sic}

Converts, resizes, and crops images in batches across eight formats, from a window or the command line.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [André Polykanine][dev-polykanine]
- Platform: Windows

### [SignalScope][signalscope] {#signalscope}

A system dashboard module for Schwung on the Ableton Move, covering processor, memory, storage, network, WiFi, and uptime, with an optional orchestra driven by the readings.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Ableton Move

### [Slack JAWS Scripts][dlee-slack] {#dlee-slack}

JAWS scripts for the Slack app.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Slash Menus][slash-menus] {#slash-menus}

Makes NVDA read the lists that open when you type a slash or an at sign in programs such as ChatGPT, Claude and WhatsApp.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Kamal Yaser][dev-yaser]
- Platform: NVDA
- Tech: Python

### [soundWave][soundwave] {#soundwave}

Renders clipboard text, typed text, files, or folders to WAV, MP3, FLAC, or M4A audio through the speech synthesizers NVDA supports, with batch processing.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA
- Tech: Python

### [Sports Scores][sports-scores] {#sports-scores}

Brings scores, standings, stats, news, play-by-play, and box scores for professional and college leagues to screen reader users in plain lists, trees, and tables.

- Available from: TestFlight beta, with the [Windows version on Kelly Ford's site][sports-scores-windows]
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Kelly Ford][dev-ford]
- Platform: iOS, Windows

### [SpotKeys][spotkeys] {#spotkeys}

Global keyboard shortcuts that control Spotify, speak the current track's details through the screen reader, and add or remove songs from your library without leaving the window you are working in; because of Spotify's limits, the developer approves each user.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Luke Leiby][dev-leiby]
- Platform: Windows
- Tech: Python, Spotify Web API, Tolk

### [Start Testing][start-testing] {#start-testing}

An accessible project management platform for tasks, bugs, milestones, reviews, and releases.

- Available from: Developer website
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Taylor Arndt][dev-arndt]
- Platform: Web

### [StationPlaylist][stationplaylist] {#stationplaylist}

Gives NVDA users accessible control of StationPlaylist radio broadcasting software.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Joseph Lee][dev-jlee]
- Platform: NVDA
- Tech: Python

### [StreamSift][streamsift] {#streamsift}

Finds public radio streams and audio files, including podcast feeds and Internet Archive items, and plays them in your chosen player or saves them as playlists.

- Available from: GitHub
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: Android, macOS, Windows
- Tech: C#, .NET 6

### [Studio Player][studio-player] {#studio-player}

Helps you learn music by ear, with speed and pitch control, loops, separate parts, chords and a tuner.

- Available from: Developer website
- Category: [Education and training](#category-education-and-training)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [Survive the Wild][survive-the-wild] {#survive-the-wild}

A multiplayer survival audio game.

- Available from: Developer website
- Category: [Games and game engines](#category-games-and-game-engines)
- Developer: [Sam Tupy][dev-tupy]
- Platform: Windows

### [Swift Agents][swift-agent-team] {#swift-agent-team}

Sixteen AI coding agents that enforce modern Swift practices, VoiceOver accessibility, security, and App Store rules.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Taylor Arndt][dev-arndt]
- Platform: Claude Code, GitHub Copilot
- Tech: Markdown agent files, Swift, SwiftUI

### [Syntherceptor][syntherceptor] {#syntherceptor}

A SAPI 5 voice for Windows that speaks through NVDA, so programs that talk through SAPI 5 use NVDA's own voice and settings and can be interrupted with a key.

- Available from: Developer website
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [James "Jamie" Teh][dev-teh]
- Platform: Windows
- Tech: C++, NSIS, SAPI 5

## T {#letter-t}

### [The Chat Place][the-chat-place] {#the-chat-place}

Gathers your chats with Claude, ChatGPT, GitHub Copilot and Muse into one session list, worked by keyboard and screen reader.

- Available from: GitHub
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Kelly Ford][dev-ford]
- Platform: Linux, macOS, Windows
- Tech: ChatGPT, Claude, Python, wxPython

### [taskmon][taskmon] {#taskmon}

A light replacement for the Windows Task Manager.

- Available from: GitHub
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Quin Gillespie][dev-gillespie]
- Platform: Windows
- Tech: Zig

### [TD Sound Manager][td-sound-manager] {#td-sound-manager}

Opens the classic Windows audio panels and switches between sound cards with global hotkeys or a menu.

- Available from: Developer website
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Dash][dev-dash]
- Platform: Windows

### [tdsr][tdsr] {#tdsr}

A lightweight screen reader for macOS and Linux terminals.

- Available from: GitHub
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Tyler Spivey][dev-spivey]
- Platform: Linux, macOS
- Tech: Python

### [TeamSpeak JAWS Scripts][dlee-teamspeak] {#dlee-teamspeak}

JAWS scripts for the TeamSpeak voice chat client.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [TeamSpeak NVDA Add-on][dlee-teamspeak-nvda] {#dlee-teamspeak-nvda}

An NVDA add-on for the TeamSpeak voice chat client.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: NVDA
- Tech: Python

### [TeamTalk JAWS Scripts and Tools][dlee-teamtalk] {#dlee-teamtalk}

JAWS scripts for TeamTalk, with the TTConv configuration converter, the Taff audio file fixer and other tools.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [TeamViewer JAWS Scripts][dlee-teamviewer] {#dlee-teamviewer}

JAWS scripts for TeamViewer remote control.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [TG Drop Deck][tg-drop-deck] {#tg-drop-deck}

A keyboard-first soundboard and playout desk for podcasts, radio, and live shows, with recording and streaming.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: macOS, Windows

### [TG Imprint][tg-imprint] {#tg-imprint}

A free, MIT-licensed writer, in open beta, that saves only tagged PDFs with real headings, lists, and picture descriptions, fills in PDF forms from a list, and rebuilds other people's PDFs as accessible ones.

- Available from: Developer website
- Category: [Documents and reading](#category-documents-and-reading)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: Windows

### [TG Spaces][tg-spaces] {#tg-spaces}

A free convolution reverb plugin with 190 rooms modeled from their acoustics, which since version 1.1 places each side of a stereo mix as its own source in the room.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: macOS, Windows

### [TifloAcosta App][tifloacosta-app] {#tifloacosta-app}

A free web app in Spanish and English that gathers guides, courses, news, and videos for screen reader users.

- Available from: Developer website, with [source on GitHub][tifloacosta-source]
- Category: [Education and training](#category-education-and-training)
- Developer: [Tony Acosta][dev-acosta]
- Platform: Android, iOS, Web, Windows
- Tech: Progressive web app

### [Time Zone Teller][time-zone-teller] {#time-zone-teller}

Speaks the current time in several time zones through the screen reader at a single keyboard shortcut.

- Available from: GitHub
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Luke Leiby][dev-leiby]
- Platform: Windows
- Tech: Python, Tolk

### [Tony's Enhancements][tonys-enhancements] {#tonys-enhancements}

A bundle of quality-of-life improvements for NVDA.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Tony Malykh][dev-malykh]
- Platform: NVDA
- Tech: Python

### [TTCom][ttcom] {#ttcom}

A command-line client for TeamTalk voice chat.

- Available from: Developer website
- Category: [Communication](#category-communication)
- Developer: [Doug Lee][dev-dlee]
- Platform: Linux, macOS, Windows
- Tech: Python

### [Tube Player][tube-player] {#tube-player}

Searches, plays and downloads from YouTube, with channels and playlists, and plays internet radio too.

- Available from: Developer website
- Category: [Media and listening](#category-media-and-listening)
- Developer: [Andrea Dessolis][dev-dessolis]
- Platform: Windows

### [Tween and OpenTween Scripts][dlee-tween] {#dlee-tween}

JAWS scripts, an NVDA add-on and resources for the Tween and OpenTween clients.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS, NVDA
- Tech: JAWS scripts, Python

### [TweeseCake][tweesecake] {#tweesecake}

A lightweight client that brings Mastodon, Bluesky, Telegram, GitHub, RSS, and other services into one keyboard-driven window of simple lists, and can also be run without its window.

- Available from: Developer website
- Category: [Communication](#category-communication)
- Developer: [Joshua Stirland][dev-stirland]
- Platform: macOS, Windows

### [Twitch JAWS Scripts][dlee-twitch] {#dlee-twitch}

JAWS scripts for Twitch.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## U {#letter-u}

### [Unigram JAWS Scripts][dlee-unigram] {#dlee-unigram}

JAWS scripts for Unigram, a reasonably accessible Telegram client for Windows.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [urlCheck][urlcheck] {#urlcheck}

Tests a whole list of web pages unattended and drafts an Accessibility Conformance Report over all 86 WCAG 2.2 success criteria.

- Available from: GitHub, with an [installer][urlcheck-setup]
- Category: [Accessibility testing and remediation](#category-accessibility-testing-and-remediation)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: axe-core, Claude (to build), Microsoft Edge, Playwright

### [urlFido][urlfido] {#urlfido}

Downloads every file of a chosen kind from a web page, driving your own Microsoft Edge so that sign-ins apply.

- Available from: GitHub, with an [installer][urlfido-setup]
- Category: [Files and system utilities](#category-files-and-system-utilities)
- Developer: [Jamal Mazrui][dev-mazrui]
- Platform: Windows
- Tech: C#, Chrome DevTools Protocol, Claude (to build), Microsoft Edge, .NET Framework

## V {#letter-v}

### [VAL: Voice, Alarm & Chimes][val] {#val}

A customizable talking and chiming clock whose alarms sound through Focus and silent mode.

- Available from: App Store
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Quinton Williams][dev-williams]
- Platform: iOS, macOS
- Tech: AlarmKit, Claude Code (to build), Swift

### [Virtual Audio Cable JAWS Scripts][dlee-vac] {#dlee-vac}

JAWS scripts for the Virtual Audio Cable applications.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Virtual Audio Cable NVDA Add-on][dlee-vac-nvda] {#dlee-vac-nvda}

An NVDA add-on for the Virtual Audio Cable applications.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: NVDA
- Tech: Python

### [Vision AI Assistant][vision-ai-assistant] {#vision-ai-assistant}

Lets users explore a photo by touch, hear live camera descriptions, find objects, and read signs and books.

- Available from: Developer website
- Category: [AI and visual assistance](#category-ai-and-visual-assistance)
- Developer: [Stephen Lovely][dev-lovely]
- Platform: Android, iOS, Web
- Tech: AI vision models, Base44 (to build), Progressive web app

### [Visual Studio Code JAWS Scripts][dlee-vscode] {#dlee-vscode}

Simple JAWS scripts for Visual Studio Code, written with Jeff Bishop.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [VLC Media Player JAWS Scripts][dlee-vlc] {#dlee-vlc}

JAWS scripts for VLC Media Player.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [vmtest][vmtest] {#vmtest}

Lets Claude Code test Windows desktop apps inside a Hyper-V virtual machine, reading each app's accessibility tree and reporting where focus lands, so testing never takes over your own keyboard and screen reader.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Kelly Ford][dev-ford]
- Platform: Claude Code, Windows
- Tech: Claude (to build), Hyper-V, PowerShell Direct

### [VO Starter][vo-starter] {#vo-starter}

Teaches new blind and low-vision iPhone and iPad users VoiceOver in short, step-by-step lessons.

- Available from: App Store
- Category: [Education and training](#category-education-and-training)
- Developer: [Michael Doise][dev-doise]
- Platform: iOS
- Tech: Swift

### [Voice-O-Matic][voice-o-matic] {#voice-o-matic}

Turns a script into finished speech for audiobooks, podcasts and radio promos, with several voices, music and sound effects, and lets you repair only the sentences you change, all from the keyboard.

- Available from: Developer website
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Jonathan Mosen][dev-mosen]
- Platform: Windows
- Tech: Auphonic, Claude, ElevenLabs

### [VoiceView][voiceview] {#voiceview}

Amazon's built-in screen reader for Fire tablets, Fire TV, and Echo Show smart displays.

- Available from: Developer website
- Category: [Screen readers and speech](#category-screen-readers-and-speech)
- Developer: [Marc Mulcahy][dev-mulcahy]
- Platform: Fire OS

## W {#letter-w}

### [WayAround][wayaround] {#wayaround}

Records and reads back details about clothing, medicine, food, and other items through reusable NFC tags.

- Available from: App Store
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Michael Doise][dev-doise]
- Platform: Android, iOS
- Tech: NFC

### [Weather Watcher Live JAWS Scripts][dlee-ww] {#dlee-ww}

JAWS scripts for Weather Watcher Live.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [WeatherFast][weatherfast] {#weatherfast}

A clutter-free weather app built by and for screen reader users, with conditions for nearby cities and decades of past weather.

- Available from: App Store, with [source on GitHub][weatherfast-source]
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Kelly Ford][dev-ford]
- Platform: iOS, Web, Windows
- Tech: HTML, JavaScript, Open-Meteo, Python, Swift, SwiftUI, wxPython

### [What Was That][what-was-that] {#what-was-that}

Keeps the last 30 seconds of what the computer plays and what its microphone hears, and saves them together as a WAV file at a hotkey.

- Available from: GitHub
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Luke Leiby][dev-leiby]
- Platform: Windows
- Tech: Claude (to build), Rust

### [WhatsApp JAWS Scripts][dlee-whatsapp] {#dlee-whatsapp}

JAWS scripts for the WhatsApp app and website, for the version released in November 2025.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [WikiFusion][wikifusion] {#wikifusion}

Looks up Wikipedia and Wiktionary in one NVDA dialog, with smart routing, a tree of results, and optional media playback.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Andre "Onj" Louis][dev-louis]
- Platform: NVDA
- Tech: Python

### [Windows App Essentials][windows-app-essentials] {#windows-app-essentials}

Improves NVDA access to the apps built into Windows.

- Available from: GitHub
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Joseph Lee][dev-jlee]
- Platform: NVDA
- Tech: Python

### [Winlink Express JAWS Scripts][dlee-winlink] {#dlee-winlink}

JAWS scripts for Winlink Express, the radio email program, published with his ham radio resources.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Wireshark JAWS Scripts][dlee-wireshark] {#dlee-wireshark}

JAWS scripts for the Wireshark network analyzer, for JAWS 2018 or later.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

### [Word Champion][word-champion] {#word-champion}

Five word games, fifty typing lessons, a talking dictionary, and a journal for blind and low-vision learners of any age, speaking through the screen reader or the Windows voice; a paid program with a 14-day free trial.

- Available from: Developer website
- Category: [Education and training](#category-education-and-training)
- Developer: [Tony Gebhard][dev-gebhard]
- Platform: Windows

### [wx-accessible-grid][wx-accessible-grid] {#wx-accessible-grid}

A wxPython data-entry grid built on each system's native table control, so screen readers can move through its rows and cells.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Taylor Arndt][dev-arndt]
- Platform: Linux, macOS, Windows
- Tech: Python, wxPython

### [wx-accessible-menubar][wx-accessible-menubar] {#wx-accessible-menubar}

Keeps the menu bars of wxPython apps reachable from the keyboard with NVDA and JAWS, even while an embedded web view has focus.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Taylor Arndt][dev-arndt]
- Platform: Windows
- Tech: Python, wxPython

### [wx-accessible-webview][wx-accessible-webview] {#wx-accessible-webview}

Makes web views embedded in Python desktop apps report correctly to screen readers such as JAWS and NVDA.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Taylor Arndt][dev-arndt]
- Platform: Windows
- Tech: Python, wxPython

## Y {#letter-y}

### [Your Medication Station][your-medication-station] {#your-medication-station}

A screen-reader-friendly web page for recording medications for people and pets, with dosage, frequency, reminder times and notes.

- Available from: GitHub, as a live page; its source is in the [repository][your-medication-station-source]
- Category: [Productivity and daily living](#category-productivity-and-daily-living)
- Developer: [Elizabeth Huffman][dev-huffman]
- Platform: Web
- Tech: ChatGPT (to build), CSS, HTML, JavaScript

### [YouTube JAWS Scripts][dlee-youtube] {#dlee-youtube}

JAWS scripts for YouTube, for JAWS 17 or later.

- Available from: Doug Lee's website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Doug Lee][dev-dlee]
- Platform: JAWS
- Tech: JAWS scripts

## Z {#letter-z}

### [Zajel][zajel] {#zajel}

Builds and sends web requests from plain labeled boxes, writing the curl command as you type and reading back the response.

- Available from: GitHub
- Category: [Developer tools and libraries](#category-developer-tools-and-libraries)
- Developer: [Ahmed Samy El-khouly][dev-samy]
- Platform: Windows
- Tech: C#, .NET Framework

### [zEdit][zedit] {#zedit}

A video and audio editor that trims, merges, and mixes clips and adds subtitles and audio description, with every screen tested with VoiceOver.

- Available from: App Store, also on [Google Play][zedit-play]
- Category: [Audio and video production](#category-audio-and-video-production)
- Developer: [Meriç Karaca][dev-karaca]
- Platform: Android, iOS

### [Zerogram][zerogram] {#zerogram}

An independent Telegram client designed from the ground up for VoiceOver.

- Available from: App Store
- Category: [Communication](#category-communication)
- Developer: [Meriç Karaca][dev-karaca]
- Platform: iOS
- Tech: TDLib

### [Zoom Professional Scripts][zoom-meetings] {#zoom-meetings}

JAWS scripts that make Zoom meetings easier to run and join, with sound cues for muted participants and raised hands.

- Available from: Developer website
- Category: [Screen reader add-ons and scripts](#category-screen-reader-add-ons-and-scripts)
- Developer: [Brian Hartgen][dev-hartgen]
- Platform: JAWS
- Tech: JAWS scripts

## Apps by Platform {#apps-by-platform}

Platforms in alphabetical order, each with its apps ordered by title. An app on several platforms appears under each.

### Ableton Move (1 app) {#platform-ableton-move}

- [SignalScope](#signalscope), Louis

### Android (15 apps) {#platform-android}

- [ACB Link](#acb-link), Doise
- [Backtalk](#backtalk), Gillespie
- [BlindPilot for Android](#blindpilot-android), Bracey
- [BlindRSS for Android](#blindrss-android), Bracey
- [Clipman](#clipman), Louis
- [evvdroid](#evvdroid), Gillespie
- [nvgt-bridge](#nvgt-bridge), Gillespie
- [Paperback](#paperback), Gillespie
- [ReVision Fitness](#revision-fitness), Merren
- [Seeing AI](#seeing-ai), Shaikh
- [StreamSift](#streamsift), Louis
- [TifloAcosta App](#tifloacosta-app), Acosta
- [Vision AI Assistant](#vision-ai-assistant), Lovely
- [WayAround](#wayaround), Doise
- [zEdit](#zedit), Karaca

### Claude Code (5 apps) {#platform-claude-code}

- [Accessibility Agents](#accessibility-agents), Arndt and Bishop
- [audio-demo and sr-test](#audio-demo), Ford
- [ClaudeSpeak](#claudespeak), Ford
- [Swift Agents](#swift-agent-team), Arndt
- [vmtest](#vmtest), Ford

### Codex CLI (1 app) {#platform-codex-cli}

- [Accessibility Agents](#accessibility-agents), Arndt and Bishop

### Fire OS (1 app) {#platform-fire-os}

- [VoiceView](#voiceview), Mulcahy

### Gemini CLI (1 app) {#platform-gemini-cli}

- [Accessibility Agents](#accessibility-agents), Arndt and Bishop

### GitHub Copilot (2 apps) {#platform-github-copilot}

- [Accessibility Agents](#accessibility-agents), Arndt and Bishop
- [Swift Agents](#swift-agent-team), Arndt

### Hardware (1 app) {#platform-hardware}

- [Graphiti](#graphiti), Perry

### iOS (27 apps) {#platform-ios}

- [ACB Link](#acb-link), Doise
- [BlindRSS for iOS](#blindrss-ios), Bracey
- [The Card Place](#card-place), Ford
- [Clipman](#clipman), Louis
- [DeyesFree](#deyesfree), Tu
- [Intersector](#intersector), Salsiccia
- [jKey](#jkey), Wallace
- [Lumin](#lumin), Ganesh
- [Paper Secretary](#paper-secretary), Jones
- [Perspective Intelligence](#perspective-intelligence), Doise
- [Perspective Meetings](#perspective-meetings), Doise and Arndt
- [PetalFeed](#petalfeed), Wallace
- [Phonon](#phonon), Louis
- [Ramblio](#ramblio), Stirland
- [ReVision Fitness](#revision-fitness), Merren
- [RSS Quick](#rss-quick), Ford
- [ScribeMe](#scribeme), Morad
- [Seeing AI](#seeing-ai), Shaikh
- [Sports Scores](#sports-scores), Ford
- [TifloAcosta App](#tifloacosta-app), Acosta
- [VAL: Voice, Alarm & Chimes](#val), Williams
- [Vision AI Assistant](#vision-ai-assistant), Lovely
- [VO Starter](#vo-starter), Doise
- [WayAround](#wayaround), Doise
- [WeatherFast](#weatherfast), Ford
- [zEdit](#zedit), Karaca
- [Zerogram](#zerogram), Karaca

### JAWS (45 apps) {#platform-jaws}

- [3CX JAWS Scripts](#dlee-3cx), Doug Lee
- [Adobe Connect JAWS Scripts](#dlee-adobeconnect), Doug Lee
- [Alexa JAWS Scripts](#dlee-alexa), Doug Lee
- [Audible JAWS Scripts](#dlee-audible), Doug Lee
- [BX, the JAWS Toolbox](#dlee-bx), Doug Lee
- [Dell Audio JAWS Scripts](#dlee-dell), Doug Lee
- [Dell Update and Dell Command Update JAWS Scripts](#dlee-dcu), Doug Lee
- [Discord JAWS Scripts](#dlee-discord), Doug Lee
- [Dixa JAWS Scripts](#dlee-dixa), Doug Lee
- [Dropbox JAWS Scripts](#dlee-dropbox), Doug Lee
- [GoldWave JAWS Scripts](#dlee-goldwave), Doug Lee
- [Google Workspace for JAWS](#google-workspace-for-jaws), Kadlik
- [Hayaemon JAWS Scripts](#dlee-hayaemon), Doug Lee
- [iaxRpt JAWS Scripts](#dlee-iaxrpt), Doug Lee
- [J-Say](#jsay), Hartgen
- [JAWS Alert Manager (JAM)](#dlee-jam), Doug Lee
- [JGauge](#dlee-jgauge), Doug Lee
- [Leasey](#leasey), Hartgen
- [ListTbl](#dlee-listtbl), Doug Lee
- [MicroSIP JAWS Scripts](#dlee-microsip), Doug Lee
- [Microsoft Teams JAWS Scripts](#dlee-teams), Doug Lee
- [Movies and TV JAWS Scripts](#dlee-mtv), Doug Lee
- [MuseScore Scripts](#dlee-musescore), Doug Lee
- [NetLogger JAWS Scripts](#dlee-netlogger), Doug Lee
- [OpenGD77CPS JAWS Scripts](#dlee-dmr), Doug Lee
- [Ramblio Scripts](#dlee-ramblio), Doug Lee
- [Rig Manager JAWS Scripts](#dlee-rig), Doug Lee
- [RS Games Scripts](#dlee-rsgames), Doug Lee
- [RT Systems RadioEngine JAWS Scripts](#dlee-radioengine), Doug Lee
- [Slack JAWS Scripts](#dlee-slack), Doug Lee
- [TeamSpeak JAWS Scripts](#dlee-teamspeak), Doug Lee
- [TeamTalk JAWS Scripts and Tools](#dlee-teamtalk), Doug Lee
- [TeamViewer JAWS Scripts](#dlee-teamviewer), Doug Lee
- [Tween and OpenTween Scripts](#dlee-tween), Doug Lee
- [Twitch JAWS Scripts](#dlee-twitch), Doug Lee
- [Unigram JAWS Scripts](#dlee-unigram), Doug Lee
- [Virtual Audio Cable JAWS Scripts](#dlee-vac), Doug Lee
- [Visual Studio Code JAWS Scripts](#dlee-vscode), Doug Lee
- [VLC Media Player JAWS Scripts](#dlee-vlc), Doug Lee
- [Weather Watcher Live JAWS Scripts](#dlee-ww), Doug Lee
- [WhatsApp JAWS Scripts](#dlee-whatsapp), Doug Lee
- [Winlink Express JAWS Scripts](#dlee-winlink), Doug Lee
- [Wireshark JAWS Scripts](#dlee-wireshark), Doug Lee
- [YouTube JAWS Scripts](#dlee-youtube), Doug Lee
- [Zoom Professional Scripts](#zoom-meetings), Hartgen

### Linux (22 apps) {#platform-linux}

- [AccessiMind OS](#accessimind-os), Arıkan
- [AccessKit](#accesskit), Campbell
- [Anova Oven Bridge](#anova-oven-bridge), Bahram
- [BlindFB](#blindfb), Bracey
- [BlindRadio](#blindradio), Bracey
- [BlindRSS](#blindrss), Bracey
- [Bookmark Tree (bmt)](#dlee-bmt), Doug Lee
- [BrailleBlaster](#brailleblaster), Boyer
- [BrailleR](#brailler), Godfrey
- [The Chat Place](#the-chat-place), Ford
- [Clipman](#clipman), Louis
- [Codestats](#codestats), Gillespie
- [DexedAccessible](#dexedaccessible), Homme
- [Emacspeak](#emacspeak), Raman
- [Liblouis](#liblouis), Boyer
- [NVGT](#nvgt), Tupy
- [Paperback](#paperback), Gillespie
- [PureLink](#purelink), El-khouly
- [scrfix](#dlee-scrfix), Doug Lee
- [tdsr](#tdsr), Spivey
- [TTCom](#ttcom), Doug Lee
- [wx-accessible-grid](#wx-accessible-grid), Arndt

### macOS (44 apps) {#platform-macos}

- [AccessKit](#accesskit), Campbell
- [AccessTerm](#accessterm), Meloy
- [Anova Oven Bridge](#anova-oven-bridge), Bahram
- [AVM (Accessible Virtual Machine)](#avm), Meloy
- [BlindFB](#blindfb), Bracey
- [BlindRadio](#blindradio), Bracey
- [BlindRSS](#blindrss), Bracey
- [Bookmark Tree (bmt)](#dlee-bmt), Doug Lee
- [BrailleBlaster](#brailleblaster), Boyer
- [BrailleR](#brailler), Godfrey
- [The Chat Place](#the-chat-place), Ford
- [Clipman](#clipman), Louis
- [Codestats](#codestats), Gillespie
- [DexedAccessible](#dexedaccessible), Homme
- [ElevenLabs Music and Sound FX Generator](#elevenlabs-music), Louis
- [ElevenLabs Speech Generator](#elevenlabs-speech), Louis
- [Emacspeak](#emacspeak), Raman
- [EqualPhoto](#equalphoto), Gillespie
- [GHManage](#ghmanage), Ford
- [Harmonic Thread](#harmonic-thread), Louis
- [Image Description Toolkit](#image-description-toolkit), Ford
- [Liblouis](#liblouis), Boyer
- [MacDirStat](#macdirstat), Gillespie
- [Native Serials](#native-serials), Louis
- [NVGT](#nvgt), Tupy
- [Paperback](#paperback), Gillespie
- [Parallels Manager](#parallels-manager), Ford
- [Perspective Intelligence](#perspective-intelligence), Doise
- [Perspective Meetings](#perspective-meetings), Doise and Arndt
- [PetalFeed](#petalfeed), Wallace
- [PureLink](#purelink), El-khouly
- [Quill](#quill), Bishop and Arndt
- [RABBIT](#rabbit), Barth
- [Ramblio](#ramblio), Stirland
- [Remote Incident Manager](#rim), Campbell
- [RSS Quick](#rss-quick), Ford
- [StreamSift](#streamsift), Louis
- [tdsr](#tdsr), Spivey
- [TG Drop Deck](#tg-drop-deck), Gebhard
- [TG Spaces](#tg-spaces), Gebhard
- [TTCom](#ttcom), Doug Lee
- [TweeseCake](#tweesecake), Stirland
- [VAL: Voice, Alarm & Chimes](#val), Williams
- [wx-accessible-grid](#wx-accessible-grid), Arndt

### NVDA (32 apps) {#platform-nvda}

- [Add-on Updater](#addon-updater), Joseph Lee
- [AI Content Describer](#ai-content-describer), Temm
- [Apollo II for NVDA](#apollo-ii-nvda), Louis
- [Audio Switcher](#audio-switcher), Yaser
- [BrowserNav](#browsernav), Malykh
- [Date Parser](#date-parser), Louis
- [FastRead](#fastread), Louis
- [HomerView](#homerview), Mazrui
- [IndentNav](#indentnav), Malykh
- [Instant Access](#instant-access), Yaser
- [Instant Timer](#instant-timer), Yaser
- [Minuter](#minuter), Louis
- [Navigation Sounds](#navigation-sounds), El-khouly
- [News Fusion](#news-fusion), Louis
- [NVDA Add-ons by Derek Riemer](#riemer-addons), Riemer
- [NVDA Coach](#nvda-coach), Gebhard
- [NVDA Composer](#nvda-composer), Louis
- [NVDA Remote](#nvda-remote), Spivey and Toth
- [Prose 2000](#prose-2000), Louis
- [Resource Monitor](#resource-monitor), Joseph Lee
- [Samsung Galaxy Voices](#samsung-galaxy-voices), Louis
- [Samsung TV Voices](#samsung-tv-voices), Louis
- [SentenceNav](#sentencenav), Malykh
- [Slash Menus](#slash-menus), Yaser
- [soundWave](#soundwave), Louis
- [StationPlaylist](#stationplaylist), Joseph Lee
- [TeamSpeak NVDA Add-on](#dlee-teamspeak-nvda), Doug Lee
- [Tony's Enhancements](#tonys-enhancements), Malykh
- [Tween and OpenTween Scripts](#dlee-tween), Doug Lee
- [Virtual Audio Cable NVDA Add-on](#dlee-vac-nvda), Doug Lee
- [WikiFusion](#wikifusion), Louis
- [Windows App Essentials](#windows-app-essentials), Joseph Lee

### REAPER (2 apps) {#platform-reaper}

- [OSARA](#osara), Teh
- [ReaKontrol](#reakontrol), Teh

### watchOS (2 apps) {#platform-watchos}

- [DeyesFree](#deyesfree), Tu
- [GoTalker](#gotalker), Tu

### Wear OS (1 app) {#platform-wear-os}

- [evvdroid](#evvdroid), Gillespie

### Web (21 apps) {#platform-web}

- [AccDC API](#accdc), Garaventa
- [AccDC Technical Style Guide](#tsg), Garaventa
- [ART (Accessibility Reporting Tool)](#art), Breitenfeldt
- [Audiom](#audiom), Biggs and Toth
- [AxSGrease](#axsgrease), Teh
- [Binclusive Content Studio](#binclusive-content-studio), Nalbant
- [Budget Tracker](#budget-tracker), Huffman
- [CAPTCHA Be Gone](#captcha-be-gone), Toth
- [The Card Place](#card-place), Ford
- [FRAME PDF Studio](#frame-pdf-studio), Breitenfeldt
- [GLOW Accessibility Toolkit](#glow), Bishop
- [Iridium](#iridium), Polykanine
- [LWorks Audio Games](#lworks), Erven
- [NFB 2026 Convention Web App](#nfb26), Meddaugh
- [NVDA Composer](#nvda-composer), Louis
- [Ramblio](#ramblio), Stirland
- [Start Testing](#start-testing), Arndt
- [TifloAcosta App](#tifloacosta-app), Acosta
- [Vision AI Assistant](#vision-ai-assistant), Lovely
- [WeatherFast](#weatherfast), Ford
- [Your Medication Station](#your-medication-station), Huffman

### Windows (118 apps) {#platform-windows}

- [2htm](#app-2htm), Mazrui
- [Accessible Live Captions](#accessible-live-captions), Ford
- [AccessiMind OS](#accessimind-os), Arıkan
- [AccessKit](#accesskit), Campbell
- [AllToMidi](#alltomidi), Louis
- [American Explorer](#american-explorer), Gebhard
- [Anova Oven Bridge](#anova-oven-bridge), Bahram
- [App2Clap](#app2clap), Teh
- [audio-demo and sr-test](#audio-demo), Ford
- [Audir (Audio Director Manager)](#dlee-audir), Doug Lee
- [BatCon](#batcon), Mazrui
- [BlindFB](#blindfb), Bracey
- [BlindRadio](#blindradio), Bracey
- [BlindRSS](#blindrss), Bracey
- [BlindTerm](#blindterm), Bracey
- [bookFido](#bookfido), Mazrui
- [Bookmark Tree (bmt)](#dlee-bmt), Doug Lee
- [BrailleBlaster](#brailleblaster), Boyer
- [BrailleKeyboard](#braillekeyboard), Adams
- [BrailleR](#brailler), Godfrey
- [The Chat Place](#the-chat-place), Ford
- [Clipman](#clipman), Louis
- [ClipType](#cliptype), El-khouly
- [Codestats](#codestats), Gillespie
- [DbDo](#dbdo), Mazrui
- [DexedAccessible](#dexedaccessible), Homme
- [EdSharp](#edsharp), Mazrui
- [ElevenLabs Music and Sound FX Generator](#elevenlabs-music), Louis
- [ElevenLabs Speech Generator](#elevenlabs-speech), Louis
- [extCheck](#extcheck), Mazrui
- [Fanfic Downloader](#fanfic-downloader), Louis
- [Fedra](#fedra), Gillespie
- [FileDentify](#filedentify), Louis
- [FileDir](#filedir), Mazrui
- [FM-DX Servers Lister](#fmdx-servers-lister), Dash
- [GHManage](#ghmanage), Ford
- [GitHub Downloader](#github-downloader), Apollaro
- [Gram Access](#gram-access), Dessolis
- [Harmonic Thread](#harmonic-thread), Louis
- [HDX Recorder](#hdx-recorder), Dessolis
- [HDX Video Edit](#hdx-video-edit), Dessolis
- [HDX VM](#hdx-vm), Dessolis
- [HearthstoneAccess Patcher](#hearthstone-patcher), Leiby
- [HomerDev](#homerdev), Mazrui
- [HomerScribe](#homerscribe), Mazrui
- [Hyper-V Manage](#hyperv-manage), Ford
- [Image Description Toolkit](#image-description-toolkit), Ford
- [JAWS](#jaws), Gordon
- [Liblouis](#liblouis), Boyer
- [LWorks Audio Games](#lworks), Erven
- [MidiCleaner](#midicleaner), Louis
- [MidiToMove](#miditomove), Louis
- [Mini Load](#mini-load), Dash
- [MoveToMidi](#movetomidi), Louis
- [naqlink](#naqlink), El-khouly
- [Native Serials](#native-serials), Louis
- [NVDA](#nvda), Curran and Teh
- [NVDA Sync](#nvda-sync), Louis
- [NVGT](#nvgt), Tupy
- [Paperback](#paperback), Gillespie
- [PCloud Access](#pcloud-access), Dessolis
- [Perspective Meetings for Windows](#perspective-meetings-for-windows), Bishop
- [PlanCake](#plancake), Polykanine
- [podHarvest](#podharvest), Bishop
- [PortableApps Sync](#portableapps-sync), Louis
- [The Prompt Vault](#prompt-vault), Gebhard
- [PureLink](#purelink), El-khouly
- [QRead](#qread), Toth
- [QuickCalc](#quickcalc), Ford
- [QuickMail](#quickmail), Ford
- [Quill](#quill), Bishop and Arndt
- [Quill Cast](#quill-cast), Bishop
- [Quill Converter](#quill-converter), Bishop
- [Quill GitHub](#quill-github), Bishop
- [Quill Inkwell](#quill-inkwell), Bishop
- [Quill Lite](#quill-lite), Bishop
- [Quill Media Player](#quill-media-player), Bishop
- [Quill Radio](#quill-radio), Bishop
- [Quill Scan](#quill-scan), Bishop
- [Quill Studio](#quill-studio), Bishop
- [Quill Transcribe](#quill-transcribe), Bishop
- [Quill Weather](#quill-weather), Bishop
- [QuillPress](#quillpress), Bishop
- [QuillVille](#quillville), Bishop
- [RABBIT](#rabbit), Barth
- [Ramblio](#ramblio), Stirland
- [Remote Incident Manager](#rim), Campbell
- [RSS Quick](#rss-quick), Ford
- [ScanMaster](#scanmaster), Moodley
- [Sensor Readout](#sensor-readout), Louis
- [SIC! (Simple Image Converter)](#sic), Polykanine
- [Sports Scores](#sports-scores), Ford
- [SpotKeys](#spotkeys), Leiby
- [StreamSift](#streamsift), Louis
- [Studio Player](#studio-player), Dessolis
- [Survive the Wild](#survive-the-wild), Tupy
- [Syntherceptor](#syntherceptor), Teh
- [taskmon](#taskmon), Gillespie
- [TD Sound Manager](#td-sound-manager), Dash
- [TG Drop Deck](#tg-drop-deck), Gebhard
- [TG Imprint](#tg-imprint), Gebhard
- [TG Spaces](#tg-spaces), Gebhard
- [TifloAcosta App](#tifloacosta-app), Acosta
- [Time Zone Teller](#time-zone-teller), Leiby
- [TTCom](#ttcom), Doug Lee
- [Tube Player](#tube-player), Dessolis
- [TweeseCake](#tweesecake), Stirland
- [urlCheck](#urlcheck), Mazrui
- [urlFido](#urlfido), Mazrui
- [vmtest](#vmtest), Ford
- [Voice-O-Matic](#voice-o-matic), Mosen
- [WeatherFast](#weatherfast), Ford
- [What Was That](#what-was-that), Leiby
- [Word Champion](#word-champion), Gebhard
- [wx-accessible-grid](#wx-accessible-grid), Arndt
- [wx-accessible-menubar](#wx-accessible-menubar), Arndt
- [wx-accessible-webview](#wx-accessible-webview), Arndt
- [Zajel](#zajel), El-khouly

## Apps by Category {#apps-by-category}

Categories in alphabetical order, each with its apps ordered by title.

### Accessibility testing and remediation (7 apps) {#category-accessibility-testing-and-remediation}

- [Accessibility Agents](#accessibility-agents), Arndt and Bishop
- [ART (Accessibility Reporting Tool)](#art), Breitenfeldt
- [AxSGrease](#axsgrease), Teh
- [extCheck](#extcheck), Mazrui
- [FRAME PDF Studio](#frame-pdf-studio), Breitenfeldt
- [GLOW Accessibility Toolkit](#glow), Bishop
- [urlCheck](#urlcheck), Mazrui

### AI and visual assistance (9 apps) {#category-ai-and-visual-assistance}

- [Binclusive Content Studio](#binclusive-content-studio), Nalbant
- [BlindPilot for Android](#blindpilot-android), Bracey
- [The Chat Place](#the-chat-place), Ford
- [EqualPhoto](#equalphoto), Gillespie
- [Image Description Toolkit](#image-description-toolkit), Ford
- [Perspective Intelligence](#perspective-intelligence), Doise
- [ScribeMe](#scribeme), Morad
- [Seeing AI](#seeing-ai), Shaikh
- [Vision AI Assistant](#vision-ai-assistant), Lovely

### Audio and video production (26 apps) {#category-audio-and-video-production}

- [AllToMidi](#alltomidi), Louis
- [App2Clap](#app2clap), Teh
- [Audir (Audio Director Manager)](#dlee-audir), Doug Lee
- [DexedAccessible](#dexedaccessible), Homme
- [ElevenLabs Music and Sound FX Generator](#elevenlabs-music), Louis
- [ElevenLabs Speech Generator](#elevenlabs-speech), Louis
- [Harmonic Thread](#harmonic-thread), Louis
- [HDX Recorder](#hdx-recorder), Dessolis
- [HDX Video Edit](#hdx-video-edit), Dessolis
- [HDX VM](#hdx-vm), Dessolis
- [HomerScribe](#homerscribe), Mazrui
- [MidiCleaner](#midicleaner), Louis
- [MidiToMove](#miditomove), Louis
- [MoveToMidi](#movetomidi), Louis
- [Native Serials](#native-serials), Louis
- [NVDA Composer](#nvda-composer), Louis
- [OSARA](#osara), Teh
- [Quill Converter](#quill-converter), Bishop
- [Quill Studio](#quill-studio), Bishop
- [RABBIT](#rabbit), Barth
- [ReaKontrol](#reakontrol), Teh
- [TG Drop Deck](#tg-drop-deck), Gebhard
- [TG Spaces](#tg-spaces), Gebhard
- [Voice-O-Matic](#voice-o-matic), Mosen
- [What Was That](#what-was-that), Leiby
- [zEdit](#zedit), Karaca

### Braille and tactile (4 apps) {#category-braille-and-tactile}

- [BrailleBlaster](#brailleblaster), Boyer
- [BrailleKeyboard](#braillekeyboard), Adams
- [Graphiti](#graphiti), Perry
- [Liblouis](#liblouis), Boyer

### Communication (11 apps) {#category-communication}

- [Accessible Live Captions](#accessible-live-captions), Ford
- [BlindFB](#blindfb), Bracey
- [Fedra](#fedra), Gillespie
- [GoTalker](#gotalker), Tu
- [Gram Access](#gram-access), Dessolis
- [Lumin](#lumin), Ganesh
- [QuickMail](#quickmail), Ford
- [Ramblio](#ramblio), Stirland
- [TTCom](#ttcom), Doug Lee
- [TweeseCake](#tweesecake), Stirland
- [Zerogram](#zerogram), Karaca

### Developer tools and libraries (20 apps) {#category-developer-tools-and-libraries}

- [AccDC API](#accdc), Garaventa
- [AccDC Technical Style Guide](#tsg), Garaventa
- [AccessKit](#accesskit), Campbell
- [AccessTerm](#accessterm), Meloy
- [audio-demo and sr-test](#audio-demo), Ford
- [BlindTerm](#blindterm), Bracey
- [BrailleR](#brailler), Godfrey
- [Codestats](#codestats), Gillespie
- [GHManage](#ghmanage), Ford
- [GitHub Downloader](#github-downloader), Apollaro
- [HomerDev](#homerdev), Mazrui
- [Iridium](#iridium), Polykanine
- [Quill GitHub](#quill-github), Bishop
- [scrfix](#dlee-scrfix), Doug Lee
- [Swift Agents](#swift-agent-team), Arndt
- [vmtest](#vmtest), Ford
- [wx-accessible-grid](#wx-accessible-grid), Arndt
- [wx-accessible-menubar](#wx-accessible-menubar), Arndt
- [wx-accessible-webview](#wx-accessible-webview), Arndt
- [Zajel](#zajel), El-khouly

### Documents and reading (15 apps) {#category-documents-and-reading}

- [2htm](#app-2htm), Mazrui
- [bookFido](#bookfido), Mazrui
- [EdSharp](#edsharp), Mazrui
- [Fanfic Downloader](#fanfic-downloader), Louis
- [Paper Secretary](#paper-secretary), Jones
- [Paperback](#paperback), Gillespie
- [PetalFeed](#petalfeed), Wallace
- [PlanCake](#plancake), Polykanine
- [QRead](#qread), Toth
- [Quill](#quill), Bishop and Arndt
- [Quill Lite](#quill-lite), Bishop
- [Quill Scan](#quill-scan), Bishop
- [RSS Quick](#rss-quick), Ford
- [ScanMaster](#scanmaster), Moodley
- [TG Imprint](#tg-imprint), Gebhard

### Education and training (6 apps) {#category-education-and-training}

- [American Explorer](#american-explorer), Gebhard
- [NVDA Coach](#nvda-coach), Gebhard
- [Studio Player](#studio-player), Dessolis
- [TifloAcosta App](#tifloacosta-app), Acosta
- [VO Starter](#vo-starter), Doise
- [Word Champion](#word-champion), Gebhard

### Files and system utilities (22 apps) {#category-files-and-system-utilities}

- [AVM (Accessible Virtual Machine)](#avm), Meloy
- [BatCon](#batcon), Mazrui
- [Clipman](#clipman), Louis
- [ClipType](#cliptype), El-khouly
- [FileDentify](#filedentify), Louis
- [FileDir](#filedir), Mazrui
- [Hyper-V Manage](#hyperv-manage), Ford
- [MacDirStat](#macdirstat), Gillespie
- [naqlink](#naqlink), El-khouly
- [NVDA Sync](#nvda-sync), Louis
- [Parallels Manager](#parallels-manager), Ford
- [PCloud Access](#pcloud-access), Dessolis
- [PortableApps Sync](#portableapps-sync), Louis
- [PureLink](#purelink), El-khouly
- [QuillVille](#quillville), Bishop
- [Remote Incident Manager](#rim), Campbell
- [Sensor Readout](#sensor-readout), Louis
- [SIC! (Simple Image Converter)](#sic), Polykanine
- [SignalScope](#signalscope), Louis
- [taskmon](#taskmon), Gillespie
- [TD Sound Manager](#td-sound-manager), Dash
- [urlFido](#urlfido), Mazrui

### Games and game engines (7 apps) {#category-games-and-game-engines}

- [The Card Place](#card-place), Ford
- [DeyesFree](#deyesfree), Tu
- [HearthstoneAccess Patcher](#hearthstone-patcher), Leiby
- [LWorks Audio Games](#lworks), Erven
- [NVGT](#nvgt), Tupy
- [nvgt-bridge](#nvgt-bridge), Gillespie
- [Survive the Wild](#survive-the-wild), Tupy

### Media and listening (16 apps) {#category-media-and-listening}

- [ACB Link](#acb-link), Doise
- [BlindRadio](#blindradio), Bracey
- [BlindRSS](#blindrss), Bracey
- [BlindRSS for Android](#blindrss-android), Bracey
- [BlindRSS for iOS](#blindrss-ios), Bracey
- [FM-DX Servers Lister](#fmdx-servers-lister), Dash
- [Mini Load](#mini-load), Dash
- [News Fusion](#news-fusion), Louis
- [podHarvest](#podharvest), Bishop
- [Quill Cast](#quill-cast), Bishop
- [Quill Media Player](#quill-media-player), Bishop
- [Quill Radio](#quill-radio), Bishop
- [Sports Scores](#sports-scores), Ford
- [SpotKeys](#spotkeys), Leiby
- [StreamSift](#streamsift), Louis
- [Tube Player](#tube-player), Dessolis

### Productivity and daily living (25 apps) {#category-productivity-and-daily-living}

- [Anova Oven Bridge](#anova-oven-bridge), Bahram
- [Audiom](#audiom), Biggs and Toth
- [Bookmark Tree (bmt)](#dlee-bmt), Doug Lee
- [Budget Tracker](#budget-tracker), Huffman
- [CAPTCHA Be Gone](#captcha-be-gone), Toth
- [Date Parser](#date-parser), Louis
- [DbDo](#dbdo), Mazrui
- [Intersector](#intersector), Salsiccia
- [jKey](#jkey), Wallace
- [NFB 2026 Convention Web App](#nfb26), Meddaugh
- [Perspective Meetings](#perspective-meetings), Doise and Arndt
- [Perspective Meetings for Windows](#perspective-meetings-for-windows), Bishop
- [The Prompt Vault](#prompt-vault), Gebhard
- [QuickCalc](#quickcalc), Ford
- [Quill Inkwell](#quill-inkwell), Bishop
- [Quill Transcribe](#quill-transcribe), Bishop
- [Quill Weather](#quill-weather), Bishop
- [QuillPress](#quillpress), Bishop
- [ReVision Fitness](#revision-fitness), Merren
- [Start Testing](#start-testing), Arndt
- [Time Zone Teller](#time-zone-teller), Leiby
- [VAL: Voice, Alarm & Chimes](#val), Williams
- [WayAround](#wayaround), Doise
- [WeatherFast](#weatherfast), Ford
- [Your Medication Station](#your-medication-station), Huffman

### Screen reader add-ons and scripts (68 apps) {#category-screen-reader-add-ons-and-scripts}

- [3CX JAWS Scripts](#dlee-3cx), Doug Lee
- [Add-on Updater](#addon-updater), Joseph Lee
- [Adobe Connect JAWS Scripts](#dlee-adobeconnect), Doug Lee
- [AI Content Describer](#ai-content-describer), Temm
- [Alexa JAWS Scripts](#dlee-alexa), Doug Lee
- [Audible JAWS Scripts](#dlee-audible), Doug Lee
- [Audio Switcher](#audio-switcher), Yaser
- [BrowserNav](#browsernav), Malykh
- [BX, the JAWS Toolbox](#dlee-bx), Doug Lee
- [Dell Audio JAWS Scripts](#dlee-dell), Doug Lee
- [Dell Update and Dell Command Update JAWS Scripts](#dlee-dcu), Doug Lee
- [Discord JAWS Scripts](#dlee-discord), Doug Lee
- [Dixa JAWS Scripts](#dlee-dixa), Doug Lee
- [Dropbox JAWS Scripts](#dlee-dropbox), Doug Lee
- [FastRead](#fastread), Louis
- [GoldWave JAWS Scripts](#dlee-goldwave), Doug Lee
- [Google Workspace for JAWS](#google-workspace-for-jaws), Kadlik
- [Hayaemon JAWS Scripts](#dlee-hayaemon), Doug Lee
- [HomerView](#homerview), Mazrui
- [iaxRpt JAWS Scripts](#dlee-iaxrpt), Doug Lee
- [IndentNav](#indentnav), Malykh
- [Instant Access](#instant-access), Yaser
- [Instant Timer](#instant-timer), Yaser
- [J-Say](#jsay), Hartgen
- [JAWS Alert Manager (JAM)](#dlee-jam), Doug Lee
- [JGauge](#dlee-jgauge), Doug Lee
- [Leasey](#leasey), Hartgen
- [ListTbl](#dlee-listtbl), Doug Lee
- [MicroSIP JAWS Scripts](#dlee-microsip), Doug Lee
- [Microsoft Teams JAWS Scripts](#dlee-teams), Doug Lee
- [Minuter](#minuter), Louis
- [Movies and TV JAWS Scripts](#dlee-mtv), Doug Lee
- [MuseScore Scripts](#dlee-musescore), Doug Lee
- [Navigation Sounds](#navigation-sounds), El-khouly
- [NetLogger JAWS Scripts](#dlee-netlogger), Doug Lee
- [NVDA Add-ons by Derek Riemer](#riemer-addons), Riemer
- [NVDA Remote](#nvda-remote), Spivey and Toth
- [OpenGD77CPS JAWS Scripts](#dlee-dmr), Doug Lee
- [Ramblio Scripts](#dlee-ramblio), Doug Lee
- [Resource Monitor](#resource-monitor), Joseph Lee
- [Rig Manager JAWS Scripts](#dlee-rig), Doug Lee
- [RS Games Scripts](#dlee-rsgames), Doug Lee
- [RT Systems RadioEngine JAWS Scripts](#dlee-radioengine), Doug Lee
- [SentenceNav](#sentencenav), Malykh
- [Slack JAWS Scripts](#dlee-slack), Doug Lee
- [Slash Menus](#slash-menus), Yaser
- [soundWave](#soundwave), Louis
- [StationPlaylist](#stationplaylist), Joseph Lee
- [TeamSpeak JAWS Scripts](#dlee-teamspeak), Doug Lee
- [TeamSpeak NVDA Add-on](#dlee-teamspeak-nvda), Doug Lee
- [TeamTalk JAWS Scripts and Tools](#dlee-teamtalk), Doug Lee
- [TeamViewer JAWS Scripts](#dlee-teamviewer), Doug Lee
- [Tony's Enhancements](#tonys-enhancements), Malykh
- [Tween and OpenTween Scripts](#dlee-tween), Doug Lee
- [Twitch JAWS Scripts](#dlee-twitch), Doug Lee
- [Unigram JAWS Scripts](#dlee-unigram), Doug Lee
- [Virtual Audio Cable JAWS Scripts](#dlee-vac), Doug Lee
- [Virtual Audio Cable NVDA Add-on](#dlee-vac-nvda), Doug Lee
- [Visual Studio Code JAWS Scripts](#dlee-vscode), Doug Lee
- [VLC Media Player JAWS Scripts](#dlee-vlc), Doug Lee
- [Weather Watcher Live JAWS Scripts](#dlee-ww), Doug Lee
- [WhatsApp JAWS Scripts](#dlee-whatsapp), Doug Lee
- [WikiFusion](#wikifusion), Louis
- [Windows App Essentials](#windows-app-essentials), Joseph Lee
- [Winlink Express JAWS Scripts](#dlee-winlink), Doug Lee
- [Wireshark JAWS Scripts](#dlee-wireshark), Doug Lee
- [YouTube JAWS Scripts](#dlee-youtube), Doug Lee
- [Zoom Professional Scripts](#zoom-meetings), Hartgen

### Screen readers and speech (15 apps) {#category-screen-readers-and-speech}

- [AccessiMind OS](#accessimind-os), Arıkan
- [Apollo II for NVDA](#apollo-ii-nvda), Louis
- [Backtalk](#backtalk), Gillespie
- [ClaudeSpeak](#claudespeak), Ford
- [Emacspeak](#emacspeak), Raman
- [evvdroid](#evvdroid), Gillespie
- [JAWS](#jaws), Gordon
- [NVDA](#nvda), Curran and Teh
- [Phonon](#phonon), Louis
- [Prose 2000](#prose-2000), Louis
- [Samsung Galaxy Voices](#samsung-galaxy-voices), Louis
- [Samsung TV Voices](#samsung-tv-voices), Louis
- [Syntherceptor](#syntherceptor), Teh
- [tdsr](#tdsr), Spivey
- [VoiceView](#voiceview), Mulcahy

## Apps by Developer {#apps-by-developer}

Developers in alphabetical order by surname, each with apps ordered by title. Each heading links to the developer's profile in Blind Developers.

### [Tony Acosta][dev-acosta] (1 app) {#by-dev-acosta}

- [TifloAcosta App](#tifloacosta-app)

### [Nicholas Adams][dev-adams] (1 app) {#by-dev-adams}

- [BrailleKeyboard](#braillekeyboard)

### [Gianluca Apollaro][dev-apollaro] (1 app) {#by-dev-apollaro}

- [GitHub Downloader](#github-downloader)

### [Sarper Arıkan][dev-arikan] (1 app) {#by-dev-arikan}

- [AccessiMind OS](#accessimind-os)

### [Taylor Arndt][dev-arndt] (8 apps) {#by-dev-arndt}

- [Accessibility Agents](#accessibility-agents)
- [Perspective Meetings](#perspective-meetings)
- [Quill](#quill)
- [Start Testing](#start-testing)
- [Swift Agents](#swift-agent-team)
- [wx-accessible-grid](#wx-accessible-grid)
- [wx-accessible-menubar](#wx-accessible-menubar)
- [wx-accessible-webview](#wx-accessible-webview)

### [Sina Bahram][dev-bahram] (1 app) {#by-dev-bahram}

- [Anova Oven Bridge](#anova-oven-bridge)

### [Toni Barth][dev-barth] (1 app) {#by-dev-barth}

- [RABBIT](#rabbit)

### [Brandon Biggs][dev-biggs] (1 app) {#by-dev-biggs}

- [Audiom](#audiom)

### [Jeff Bishop][dev-bishop] (18 apps) {#by-dev-bishop}

- [Accessibility Agents](#accessibility-agents)
- [GLOW Accessibility Toolkit](#glow)
- [Perspective Meetings for Windows](#perspective-meetings-for-windows)
- [podHarvest](#podharvest)
- [Quill](#quill)
- [Quill Cast](#quill-cast)
- [Quill Converter](#quill-converter)
- [Quill GitHub](#quill-github)
- [Quill Inkwell](#quill-inkwell)
- [Quill Lite](#quill-lite)
- [Quill Media Player](#quill-media-player)
- [Quill Radio](#quill-radio)
- [Quill Scan](#quill-scan)
- [Quill Studio](#quill-studio)
- [Quill Transcribe](#quill-transcribe)
- [Quill Weather](#quill-weather)
- [QuillPress](#quillpress)
- [QuillVille](#quillville)

### [John Boyer][dev-boyer] (2 apps) {#by-dev-boyer}

- [BrailleBlaster](#brailleblaster)
- [Liblouis](#liblouis)

### [Brandon Bracey][dev-bracey] (7 apps) {#by-dev-bracey}

- [BlindFB](#blindfb)
- [BlindPilot for Android](#blindpilot-android)
- [BlindRadio](#blindradio)
- [BlindRSS for Android](#blindrss-android)
- [BlindRSS for iOS](#blindrss-ios)
- [BlindRSS](#blindrss)
- [BlindTerm](#blindterm)

### [Tristen Breitenfeldt][dev-breitenfeldt] (2 apps) {#by-dev-breitenfeldt}

- [ART (Accessibility Reporting Tool)](#art)
- [FRAME PDF Studio](#frame-pdf-studio)

### [Matt Campbell][dev-campbell] (2 apps) {#by-dev-campbell}

- [AccessKit](#accesskit)
- [Remote Incident Manager](#rim)

### [Michael "Mick" Curran][dev-curran] (1 app) {#by-dev-curran}

- [NVDA](#nvda)

### [Dash][dev-dash] (3 apps) {#by-dev-dash}

- [FM-DX Servers Lister](#fmdx-servers-lister)
- [Mini Load](#mini-load)
- [TD Sound Manager](#td-sound-manager)

### [Andrea Dessolis][dev-dessolis] (7 apps) {#by-dev-dessolis}

- [Gram Access](#gram-access)
- [HDX Recorder](#hdx-recorder)
- [HDX Video Edit](#hdx-video-edit)
- [HDX VM](#hdx-vm)
- [PCloud Access](#pcloud-access)
- [Studio Player](#studio-player)
- [Tube Player](#tube-player)

### [Michael Doise][dev-doise] (5 apps) {#by-dev-doise}

- [ACB Link](#acb-link)
- [Perspective Intelligence](#perspective-intelligence)
- [Perspective Meetings](#perspective-meetings)
- [VO Starter](#vo-starter)
- [WayAround](#wayaround)

### [Ahmed Samy El-khouly][dev-samy] (5 apps) {#by-dev-samy}

- [ClipType](#cliptype)
- [naqlink](#naqlink)
- [Navigation Sounds](#navigation-sounds)
- [PureLink](#purelink)
- [Zajel](#zajel)

### [Liam Erven][dev-erven] (1 app) {#by-dev-erven}

- [LWorks Audio Games](#lworks)

### [Kelly Ford][dev-ford] (15 apps) {#by-dev-ford}

- [Accessible Live Captions](#accessible-live-captions)
- [audio-demo and sr-test](#audio-demo)
- [The Card Place](#card-place)
- [The Chat Place](#the-chat-place)
- [ClaudeSpeak](#claudespeak)
- [GHManage](#ghmanage)
- [Hyper-V Manage](#hyperv-manage)
- [Image Description Toolkit](#image-description-toolkit)
- [Parallels Manager](#parallels-manager)
- [QuickCalc](#quickcalc)
- [QuickMail](#quickmail)
- [RSS Quick](#rss-quick)
- [Sports Scores](#sports-scores)
- [vmtest](#vmtest)
- [WeatherFast](#weatherfast)

### [Sriram Ganesh][dev-ganesh] (1 app) {#by-dev-ganesh}

- [Lumin](#lumin)

### [Bryan Garaventa][dev-garaventa] (2 apps) {#by-dev-garaventa}

- [AccDC API](#accdc)
- [AccDC Technical Style Guide](#tsg)

### [Tony Gebhard][dev-gebhard] (7 apps) {#by-dev-gebhard}

- [American Explorer](#american-explorer)
- [NVDA Coach](#nvda-coach)
- [The Prompt Vault](#prompt-vault)
- [TG Drop Deck](#tg-drop-deck)
- [TG Imprint](#tg-imprint)
- [TG Spaces](#tg-spaces)
- [Word Champion](#word-champion)

### [Quin Gillespie][dev-gillespie] (9 apps) {#by-dev-gillespie}

- [Backtalk](#backtalk)
- [Codestats](#codestats)
- [EqualPhoto](#equalphoto)
- [evvdroid](#evvdroid)
- [Fedra](#fedra)
- [MacDirStat](#macdirstat)
- [nvgt-bridge](#nvgt-bridge)
- [Paperback](#paperback)
- [taskmon](#taskmon)

### [Jonathan Godfrey][dev-godfrey] (1 app) {#by-dev-godfrey}

- [BrailleR](#brailler)

### [Glen Gordon][dev-gordon] (1 app) {#by-dev-gordon}

- [JAWS](#jaws)

### [Brian Hartgen][dev-hartgen] (3 apps) {#by-dev-hartgen}

- [J-Say](#jsay)
- [Leasey](#leasey)
- [Zoom Professional Scripts](#zoom-meetings)

### [Ted Henter][dev-henter] (1 app) {#by-dev-henter}

- [JAWS](#jaws)

### [Jim Homme][dev-homme] (1 app) {#by-dev-homme}

- [DexedAccessible](#dexedaccessible)

### [Elizabeth Huffman][dev-huffman] (2 apps) {#by-dev-huffman}

- [Budget Tracker](#budget-tracker)
- [Your Medication Station](#your-medication-station)

### [VaShaun Jones][dev-jones-vashaun] (1 app) {#by-dev-jones-vashaun}

- [Paper Secretary](#paper-secretary)

### [Cory Kadlik][dev-kadlik] (1 app) {#by-dev-kadlik}

- [Google Workspace for JAWS](#google-workspace-for-jaws)

### [Meriç Karaca][dev-karaca] (2 apps) {#by-dev-karaca}

- [zEdit](#zedit)
- [Zerogram](#zerogram)

### [Doug Lee][dev-dlee] (47 apps) {#by-dev-dlee}

- [3CX JAWS Scripts](#dlee-3cx)
- [Adobe Connect JAWS Scripts](#dlee-adobeconnect)
- [Alexa JAWS Scripts](#dlee-alexa)
- [Audible JAWS Scripts](#dlee-audible)
- [Audir (Audio Director Manager)](#dlee-audir)
- [Bookmark Tree (bmt)](#dlee-bmt)
- [BX, the JAWS Toolbox](#dlee-bx)
- [Dell Audio JAWS Scripts](#dlee-dell)
- [Dell Update and Dell Command Update JAWS Scripts](#dlee-dcu)
- [Discord JAWS Scripts](#dlee-discord)
- [Dixa JAWS Scripts](#dlee-dixa)
- [Dropbox JAWS Scripts](#dlee-dropbox)
- [GoldWave JAWS Scripts](#dlee-goldwave)
- [Hayaemon JAWS Scripts](#dlee-hayaemon)
- [iaxRpt JAWS Scripts](#dlee-iaxrpt)
- [JAWS Alert Manager (JAM)](#dlee-jam)
- [JGauge](#dlee-jgauge)
- [ListTbl](#dlee-listtbl)
- [MicroSIP JAWS Scripts](#dlee-microsip)
- [Microsoft Teams JAWS Scripts](#dlee-teams)
- [Movies and TV JAWS Scripts](#dlee-mtv)
- [MuseScore Scripts](#dlee-musescore)
- [NetLogger JAWS Scripts](#dlee-netlogger)
- [OpenGD77CPS JAWS Scripts](#dlee-dmr)
- [Ramblio Scripts](#dlee-ramblio)
- [Rig Manager JAWS Scripts](#dlee-rig)
- [RS Games Scripts](#dlee-rsgames)
- [RT Systems RadioEngine JAWS Scripts](#dlee-radioengine)
- [scrfix](#dlee-scrfix)
- [Slack JAWS Scripts](#dlee-slack)
- [TeamSpeak JAWS Scripts](#dlee-teamspeak)
- [TeamSpeak NVDA Add-on](#dlee-teamspeak-nvda)
- [TeamTalk JAWS Scripts and Tools](#dlee-teamtalk)
- [TeamViewer JAWS Scripts](#dlee-teamviewer)
- [TTCom](#ttcom)
- [Tween and OpenTween Scripts](#dlee-tween)
- [Twitch JAWS Scripts](#dlee-twitch)
- [Unigram JAWS Scripts](#dlee-unigram)
- [Virtual Audio Cable JAWS Scripts](#dlee-vac)
- [Virtual Audio Cable NVDA Add-on](#dlee-vac-nvda)
- [Visual Studio Code JAWS Scripts](#dlee-vscode)
- [VLC Media Player JAWS Scripts](#dlee-vlc)
- [Weather Watcher Live JAWS Scripts](#dlee-ww)
- [WhatsApp JAWS Scripts](#dlee-whatsapp)
- [Winlink Express JAWS Scripts](#dlee-winlink)
- [Wireshark JAWS Scripts](#dlee-wireshark)
- [YouTube JAWS Scripts](#dlee-youtube)

### [Joseph Lee][dev-jlee] (4 apps) {#by-dev-jlee}

- [Add-on Updater](#addon-updater)
- [Resource Monitor](#resource-monitor)
- [StationPlaylist](#stationplaylist)
- [Windows App Essentials](#windows-app-essentials)

### [Luke Leiby][dev-leiby] (4 apps) {#by-dev-leiby}

- [HearthstoneAccess Patcher](#hearthstone-patcher)
- [SpotKeys](#spotkeys)
- [Time Zone Teller](#time-zone-teller)
- [What Was That](#what-was-that)

### [Andre "Onj" Louis][dev-louis] (28 apps) {#by-dev-louis}

- [AllToMidi](#alltomidi)
- [Apollo II for NVDA](#apollo-ii-nvda)
- [Clipman](#clipman)
- [Date Parser](#date-parser)
- [ElevenLabs Music and Sound FX Generator](#elevenlabs-music)
- [ElevenLabs Speech Generator](#elevenlabs-speech)
- [Fanfic Downloader](#fanfic-downloader)
- [FastRead](#fastread)
- [FileDentify](#filedentify)
- [Harmonic Thread](#harmonic-thread)
- [MidiCleaner](#midicleaner)
- [MidiToMove](#miditomove)
- [Minuter](#minuter)
- [MoveToMidi](#movetomidi)
- [Native Serials](#native-serials)
- [News Fusion](#news-fusion)
- [NVDA Composer](#nvda-composer)
- [NVDA Sync](#nvda-sync)
- [Phonon](#phonon)
- [PortableApps Sync](#portableapps-sync)
- [Prose 2000](#prose-2000)
- [Samsung Galaxy Voices](#samsung-galaxy-voices)
- [Samsung TV Voices](#samsung-tv-voices)
- [Sensor Readout](#sensor-readout)
- [SignalScope](#signalscope)
- [soundWave](#soundwave)
- [StreamSift](#streamsift)
- [WikiFusion](#wikifusion)

### [Stephen Lovely][dev-lovely] (1 app) {#by-dev-lovely}

- [Vision AI Assistant](#vision-ai-assistant)

### [Tony Malykh][dev-malykh] (4 apps) {#by-dev-malykh}

- [BrowserNav](#browsernav)
- [IndentNav](#indentnav)
- [SentenceNav](#sentencenav)
- [Tony's Enhancements](#tonys-enhancements)

### [Jamal Mazrui][dev-mazrui] (12 apps) {#by-dev-mazrui}

- [2htm](#app-2htm)
- [BatCon](#batcon)
- [bookFido](#bookfido)
- [DbDo](#dbdo)
- [EdSharp](#edsharp)
- [extCheck](#extcheck)
- [FileDir](#filedir)
- [HomerDev](#homerdev)
- [HomerScribe](#homerscribe)
- [HomerView](#homerview)
- [urlCheck](#urlcheck)
- [urlFido](#urlfido)

### [J.J. Meddaugh][dev-meddaugh] (1 app) {#by-dev-meddaugh}

- [NFB 2026 Convention Web App](#nfb26)

### [Allison Meloy][dev-meloy] (2 apps) {#by-dev-meloy}

- [AccessTerm](#accessterm)
- [AVM (Accessible Virtual Machine)](#avm)

### [Tyler Merren][dev-merren] (1 app) {#by-dev-merren}

- [ReVision Fitness](#revision-fitness)

### [Deenadayalan Moodley][dev-moodley] (1 app) {#by-dev-moodley}

- [ScanMaster](#scanmaster)

### [Mark Morad][dev-morad] (1 app) {#by-dev-morad}

- [ScribeMe](#scribeme)

### [Jonathan Mosen][dev-mosen] (1 app) {#by-dev-mosen}

- [Voice-O-Matic](#voice-o-matic)

### [Marc Mulcahy][dev-mulcahy] (1 app) {#by-dev-mulcahy}

- [VoiceView](#voiceview)

### [Atakan Nalbant][dev-nalbant] (1 app) {#by-dev-nalbant}

- [Binclusive Content Studio](#binclusive-content-studio)

### [Ken Perry][dev-perry] (1 app) {#by-dev-perry}

- [Graphiti](#graphiti)

### [André Polykanine][dev-polykanine] (3 apps) {#by-dev-polykanine}

- [Iridium](#iridium)
- [PlanCake](#plancake)
- [SIC! (Simple Image Converter)](#sic)

### [T. V. Raman][dev-raman] (1 app) {#by-dev-raman}

- [Emacspeak](#emacspeak)

### [Derek Riemer][dev-riemer] (1 app) {#by-dev-riemer}

- [NVDA Add-ons by Derek Riemer](#riemer-addons)

### [Marco Salsiccia][dev-salsiccia] (1 app) {#by-dev-salsiccia}

- [Intersector](#intersector)

### [Saqib Shaikh][dev-shaikh] (1 app) {#by-dev-shaikh}

- [Seeing AI](#seeing-ai)

### [Tyler Spivey][dev-spivey] (2 apps) {#by-dev-spivey}

- [NVDA Remote](#nvda-remote)
- [tdsr](#tdsr)

### [Joshua Stirland][dev-stirland] (2 apps) {#by-dev-stirland}

- [Ramblio](#ramblio)
- [TweeseCake](#tweesecake)

### [James "Jamie" Teh][dev-teh] (6 apps) {#by-dev-teh}

- [App2Clap](#app2clap)
- [AxSGrease](#axsgrease)
- [NVDA](#nvda)
- [OSARA](#osara)
- [ReaKontrol](#reakontrol)
- [Syntherceptor](#syntherceptor)

### [Carter Temm][dev-temm] (1 app) {#by-dev-temm}

- [AI Content Describer](#ai-content-describer)

### [Christopher "Q" Toth][dev-toth] (4 apps) {#by-dev-toth}

- [Audiom](#audiom)
- [CAPTCHA Be Gone](#captcha-be-gone)
- [NVDA Remote](#nvda-remote)
- [QRead](#qread)

### [Harrison Tu][dev-tu] (2 apps) {#by-dev-tu}

- [DeyesFree](#deyesfree)
- [GoTalker](#gotalker)

### [Sam Tupy][dev-tupy] (2 apps) {#by-dev-tupy}

- [NVGT](#nvgt)
- [Survive the Wild](#survive-the-wild)

### [Jamie Wallace][dev-wallace] (2 apps) {#by-dev-wallace}

- [jKey](#jkey)
- [PetalFeed](#petalfeed)

### [Quinton Williams][dev-williams] (1 app) {#by-dev-williams}

- [VAL: Voice, Alarm & Chimes](#val)

### [Kamal Yaser][dev-yaser] (4 apps) {#by-dev-yaser}

- [Audio Switcher](#audio-switcher)
- [Instant Access](#instant-access)
- [Instant Timer](#instant-timer)
- [Slash Menus](#slash-menus)

[accessimind-os]: https://github.com/sarperarikan/AccessiMind-OS
[anova-oven-bridge]: https://github.com/sinabahram/anova-oven-bridge
[app-2htm]: https://github.com/JamalMazrui/2htm
[audio-switcher]: https://github.com/kamalyaser31/nvda-audio-switcher
[audiom]: https://audiom.net/
[backtalk]: https://github.com/trypsynth/backtalk
[binclusive-content-studio]: https://studio.binclusive.io/signup
[brailler]: https://github.com/ajrgodfrey/BrailleR
[cliptype]: https://github.com/ahmedthebest31/ClipType
[deyesfree]: https://apps.apple.com/us/app/deyesfree/id1551470604
[equalphoto]: https://github.com/trypsynth/EqualPhoto
[github-downloader]: https://github.com/GianlucaApollaro/Github-Downloader
[acb-link]: https://link.acb.org/
[accdc]: https://github.com/WhatSock/accdc
[google-workspace-for-jaws]: https://github.com/corykad/google-workspace-for-jaws
[gotalker]: https://apps.apple.com/us/app/id1563978592
[gram-access]: https://andreadessolis.com/en/gramaccess.html
[harmonic-thread]: https://github.com/OnjLouis/Harmonic-Thread
[hdx-recorder]: https://andreadessolis.com/en/hdx-recorder.html
[hdx-video-edit]: https://andreadessolis.com/en/hdx-video-edit.html
[hdx-vm]: https://andreadessolis.com/en/hdx-vm.html
[instant-access]: https://github.com/kamalyaser31/instantAccess
[instant-timer]: https://github.com/kamalyaser31/instantTimer
[jkey]: https://apps.apple.com/us/app/jkey-accessible-keyboard/id6746700520
[macdirstat]: https://github.com/trypsynth/MacDirStat
[naqlink]: https://github.com/ahmedthebest31/naqlink
[navigation-sounds]: https://github.com/ahmedthebest31/navsounds
[paper-secretary]: https://apps.apple.com/us/app/paper-secretary/id6834084891
[pcloud-access]: https://andreadessolis.com/en/pcloud-access.html
[perspective-meetings]: https://apps.apple.com/app/id6482987795
[perspective-meetings-for-windows]: https://www.quillforall.org/meetings
[petalfeed]: https://apps.apple.com/us/app/petalfeed-rss-reader/id6760257782
[podharvest]: https://github.com/Community-Access/podharvest
[purelink]: https://github.com/ahmedthebest31/PureLink
[quill-cast]: https://quillforall.org/docs/cast-userguide.html
[quill-converter]: https://quillforall.org/converter.html
[quill-github]: https://quillforall.org/docs/quillgithub-userguide.html
[quill-inkwell]: https://quillforall.org/docs/inkwell-userguide.html
[quill-lite]: https://quillforall.org/quilllite.html
[quill-media-player]: https://quillforall.org/docs/player-userguide.html
[quill-scan]: http://www.quillforall.org/scan
[quill-studio]: https://quillforall.org/docs/studio-userguide.html
[quill-transcribe]: https://quillforall.org/docs/transcribe-userguide.html
[quill-weather]: https://quillforall.org/weather/
[quillpress]: https://quillforall.org/docs/quillpress-userguide.html
[quillville]: https://www.quillforall.org/quillville/
[rabbit]: https://github.com/Timtam/rabbit
[scanmaster]: https://github.com/DeenadayalanMoodley/ScanMaster-releases/releases
[slash-menus]: https://github.com/kamalyaser31/slashMenus
[streamsift]: https://github.com/OnjLouis/StreamSift
[studio-player]: https://andreadessolis.com/en/studio-player.html
[the-chat-place]: https://github.com/TheIdeaPlace/AIChat
[tsg]: https://github.com/WhatSock/tsg
[accessibility-agents]: https://github.com/Community-Access/accessibility-agents
[accessible-live-captions]: https://github.com/kellylford/LiveCaptionsWithAccessibility/releases
[accesskit]: https://github.com/AccessKit/accesskit
[addon-updater]: https://github.com/josephsl/addonUpdater
[ai-content-describer]: https://github.com/cartertemm/AI-content-describer
[alltomidi]: https://github.com/OnjLouis/AllToMidi/releases
[art]: https://github.com/ripplelearning/ART
[bookfido]: https://github.com/JamalMazrui/bookFido
[brailleblaster]: https://www.brailleblaster.org/
[braillekeyboard]: https://apps.microsoft.com/detail/9mvrrhnbb5xc
[browsernav]: https://github.com/mltony/nvda-browser-nav
[captcha-be-gone]: https://getaccessibleapps.com/
[card-place]: https://github.com/kellylford/TheWorkBench
[claudespeak]: https://github.com/kellylford/TheWorkBench
[clipman]: https://github.com/OnjLouis/Clipman
[codestats]: https://github.com/trypsynth/codestats
[dbdo]: https://github.com/JamalMazrui/DbDo
[edsharp]: https://github.com/JamalMazrui/EdSharp
[emacspeak]: https://github.com/tvraman/emacspeak
[evvdroid]: https://github.com/trypsynth/evvdroid
[extcheck]: https://github.com/JamalMazrui/extCheck
[fedra]: https://github.com/trypsynth/fedra
[filedentify]: https://github.com/OnjLouis/FileDentify/releases/tag/v1.1
[filedir]: https://github.com/JamalMazrui/FileDir
[fmdx-servers-lister]: https://tdprograms.ovh/pfiles/FmdxServersLister.rar
[frame-pdf-studio]: https://github.com/ripplelearning/Frame-PDF-Studio
[ghmanage]: https://github.com/kellylford/GHManage
[glow]: https://bits-acb.org/
[graphiti]: https://www.aph.org/
[homerdev]: https://github.com/JamalMazrui/HomerDev
[homerscribe]: https://github.com/JamalMazrui/HomerScribe
[homerview]: https://github.com/JamalMazrui/HomerView
[hyperv-manage]: https://github.com/TheIdeaPlace/HyperVManage
[image-description-toolkit]: https://github.com/kellylford/Image-Description-Toolkit
[indentnav]: https://addons.nvda-project.org/addons/IndentNav.da.html
[iridium]: https://github.com/Oire/Iridium-php
[jsay]: https://hartgenconsultancy.com/j-say/
[jaws]: https://www.freedomscientific.com/products/software/jaws/
[leasey]: https://hartgenconsultancy.com/leaseycentral/
[liblouis]: https://github.com/liblouis/liblouis
[lworks]: https://l-works.net/
[midicleaner]: https://github.com/OnjLouis/midi-cleaner/releases
[mini-load]: https://tdprograms.ovh/pfiles/mlng.rar
[native-serials]: https://github.com/OnjLouis/NativeSerials/releases
[nfb26]: https://nfb26.atguys.com/
[nvda]: https://github.com/nvaccess/nvda
[riemer-addons]: https://github.com/derekriemer
[nvda-coach]: https://github.com/tonygeb23/nvdaCoach-
[nvda-remote]: https://github.com/NVDARemote/NVDARemote
[nvgt]: https://github.com/samtupy/nvgt
[nvgt-bridge]: https://github.com/trypsynth/nvgt-bridge
[osara]: https://github.com/jcsteh/osara
[paperback]: https://paperback.dev/
[perspective-intelligence]: https://techopolis.app/home
[plancake]: https://plan-cake.oire.dev/
[qread]: https://getaccessibleapps.com/
[quickmail]: https://github.com/kellylford/QuickMail
[quill]: https://github.com/Community-Access/quill
[quill-radio]: https://quillforall.org/radio.html
[rim]: https://pneumasolutions.com/remote-incident-manager/
[resource-monitor]: https://addons.nvda-project.org/addons/resourceMonitor
[revision-fitness]: https://play.google.com/store/apps/details?id=com.revision.fitness
[rss-quick]: https://github.com/kellylford/rssquick
[scribeme]: https://apps.apple.com/us/app/scribeme/id6739640292
[seeing-ai]: https://apps.apple.com/us/app/seeing-ai/id999062298
[sensor-readout]: https://github.com/OnjLouis/accessible-sensor-readout
[sentencenav]: https://github.com/mltony/nvda-sentence-nav
[sic]: https://github.com/Oire/sic
[sports-scores]: https://testflight.apple.com/join/128FeTqx
[start-testing]: https://starttesting.net/
[stationplaylist]: https://github.com/josephsl/stationPlaylist
[survive-the-wild]: https://samtupy.com/
[swift-agent-team]: https://github.com/Techopolis/swift-agents
[taskmon]: https://github.com/trypsynth/taskmon
[td-sound-manager]: https://tdprograms.ovh/pfiles/SoundManager.rar
[tdsr]: https://github.com/tspivey/tdsr
[tg-drop-deck]: https://github.com/tonygeb23/tg-drop-deck
[tifloacosta-app]: https://tifloacosta.com/
[tonys-enhancements]: https://github.com/mltony/nvda-tonys-enhancements
[ttcom]: https://dlee.org/teamtalk/
[tube-player]: https://andreadessolis.com/en/tube-player.html
[urlcheck]: https://github.com/JamalMazrui/urlCheck
[urlfido]: https://github.com/JamalMazrui/urlFido
[val]: https://apps.apple.com/us/app/val-voice-alarm-chimes/id6760596283
[vision-ai-assistant]: https://visionaiassistant.com
[vmtest]: https://github.com/kellylford/TheWorkBench
[vo-starter]: https://apps.apple.com/us/app/vo-starter/id6455786629
[voice-o-matic]: https://mosen.org/voiceomatic/
[voiceview]: https://www.amazon.com/b?node=21213727011
[intersector]: https://apps.apple.com/us/app/intersector/id6777891238
[lumin]: https://apps.apple.com/app/id6762822189
[wayaround]: https://apps.apple.com/us/app/wayaround-tag-and-scan/id1294361140
[weatherfast]: https://apps.apple.com/us/app/weather-fast/id6757891543
[windows-app-essentials]: https://github.com/josephsl/wintenApps
[wx-accessible-grid]: https://github.com/Community-Access/wx-accessible-grid
[wx-accessible-menubar]: https://github.com/Community-Access/wx-accessible-menubar
[wx-accessible-webview]: https://github.com/Community-Access/wx-accessible-webview
[zajel]: https://github.com/ahmedthebest31/Zajel
[zedit]: https://apps.apple.com/us/app/zedit/id6768833999
[zerogram]: https://apps.apple.com/us/app/zerogram/id6792581455
[zoom-meetings]: https://hartgenconsultancy.com/zoom-professional-scripts/
[american-explorer]: https://tgstudios.app/american-explorer/
[prompt-vault]: https://tgstudios.app/prompt-vault/
[tg-imprint]: https://tgstudios.app/tg-imprint/
[tg-spaces]: https://tgstudios.app/spaces/
[word-champion]: https://tgstudios.app/word-champion/
[apollo-ii-nvda]: https://github.com/OnjLouis/apolloJuno/releases
[date-parser]: https://github.com/OnjLouis/dateParser/releases
[elevenlabs-music]: https://github.com/OnjLouis/ElevenLabsMusicGenerator
[elevenlabs-speech]: https://github.com/OnjLouis/ElevenLabsSpeechGenerator/releases
[fanfic-downloader]: https://github.com/OnjLouis/fanfic-downloader/releases
[fastread]: https://github.com/OnjLouis/fastRead/releases
[miditomove]: https://github.com/OnjLouis/MidiToMove/releases
[minuter]: https://github.com/OnjLouis/Minuter/releases
[movetomidi]: https://github.com/OnjLouis/MoveToMidi/releases
[news-fusion]: https://github.com/OnjLouis/newsFusion/releases
[nvda-composer]: https://github.com/OnjLouis/nvdaComposer/releases
[nvda-sync]: https://github.com/OnjLouis/NVDASync/releases
[portableapps-sync]: https://github.com/OnjLouis/PortableAppsSync/releases
[prose-2000]: https://github.com/OnjLouis/prose2000/releases
[samsung-galaxy-voices]: https://github.com/OnjLouis/samsungGalaxyVoices/releases
[samsung-tv-voices]: https://github.com/OnjLouis/samsungTVVoices/releases
[signalscope]: https://github.com/OnjLouis/schwung-signalscope/releases
[soundwave]: https://github.com/OnjLouis/soundWave/releases
[wikifusion]: https://github.com/OnjLouis/wikiFusion/releases
[blindfb]: https://github.com/serrebidev/BlindFB
[blindpilot-android]: https://github.com/serrebidev/BlindPilot-Android/releases
[blindradio]: https://github.com/serrebidev/blindradio
[blindrss]: https://github.com/serrebidev/BlindRSS
[blindrss-android]: https://github.com/serrebidev/BlindRSS-Android/releases
[blindrss-ios]: https://github.com/serrebidev/BlindRSS-iOS
[blindterm]: https://github.com/serrebidev/BlindTerm/releases
[hearthstone-patcher]: https://github.com/leibylucw/hearthstone-access-patcher/releases
[spotkeys]: https://github.com/leibylucw/spot-keys
[time-zone-teller]: https://github.com/leibylucw/time-zone-teller
[what-was-that]: https://github.com/leibylucw/what_was_that
[accessterm]: https://github.com/allisonfm85/AccessTerm
[avm]: https://github.com/allisonfm85/accessible-virtual-machine
[dlee-3cx]: https://dlee.org/3cx/
[dlee-adobeconnect]: https://dlee.org/adobeconnect/
[dlee-alexa]: https://dlee.org/alexa/
[dlee-audible]: https://dlee.org/audible/
[dlee-audir]: https://dlee.org/audir/
[dlee-bmt]: https://dlee.org/bmt/
[dlee-bx]: https://dlee.org/bx/
[dlee-dell]: https://dlee.org/dell/
[dlee-dcu]: https://dlee.org/dcu/
[dlee-discord]: https://dlee.org/discord/
[dlee-dixa]: https://dlee.org/dixa/
[dlee-dropbox]: https://dlee.org/dropbox/
[dlee-goldwave]: https://dlee.org/goldwave/
[dlee-hayaemon]: https://dlee.org/hayaemon/
[dlee-jam]: https://dlee.org/jam/
[dlee-jgauge]: https://dlee.org/jgauge/
[dlee-listtbl]: https://dlee.org/listtbl/
[dlee-microsip]: https://dlee.org/microsip/
[dlee-mtv]: https://dlee.org/mtv/
[dlee-musescore]: https://dlee.org/musescore3/
[dlee-ramblio]: https://dlee.org/ramblio/
[ramblio]: https://apps.apple.com/us/app/ramblio/id6749940956
[tweesecake]: https://tweesecake.app/
[dlee-rig]: https://dlee.org/rig/
[dlee-rsgames]: https://dlee.org/rsgames/
[dlee-scrfix]: https://dlee.org/scrfix/
[dlee-slack]: https://dlee.org/slack/
[dlee-teams]: https://dlee.org/teams/
[dlee-teamspeak]: https://dlee.org/teamspeak/
[dlee-teamspeak-nvda]: https://dlee.org/teamspeak/NVDA/
[dlee-teamtalk]: https://dlee.org/teamtalk/
[dlee-teamviewer]: https://dlee.org/teamviewer/
[dlee-tween]: https://dlee.org/tween/
[dlee-twitch]: https://dlee.org/twitch/
[dlee-unigram]: https://dlee.org/unigram/
[dlee-vac]: https://dlee.org/vac/
[dlee-vac-nvda]: https://dlee.org/vac/NVDA/
[dlee-vlc]: https://dlee.org/vlc/
[dlee-vscode]: https://dlee.org/vscode/
[dlee-whatsapp]: https://dlee.org/whatsapp/
[dlee-wireshark]: https://dlee.org/wireshark/
[dlee-ww]: https://dlee.org/ww/
[dlee-youtube]: https://dlee.org/youtube/
[dlee-dmr]: https://www.dlee.org/dmr/
[dlee-netlogger]: https://www.dlee.org/ham/netlogger
[dlee-radioengine]: https://www.dlee.org/ham/radioEngine/
[dlee-iaxrpt]: https://www.dlee.org/ham/iaxrpt/
[dlee-winlink]: https://dlee.org/ham/
[batcon]: https://github.com/JamalMazrui/BatCon
[app2clap]: https://app2clap.jantrid.net/
[audio-demo]: https://github.com/kellylford/TheWorkBench/tree/main/audio-demo
[axsgrease]: https://github.com/jcsteh/axSGrease
[budget-tracker]: https://ehuffman1706.github.io/Budget-App-HTML/
[budget-tracker-source]: https://github.com/EHuffman1706/Budget-App-HTML
[parallels-manager]: https://github.com/TheIdeaPlace/ParallelsManager
[quickcalc]: https://github.com/kellylford/TheWorkBench/tree/main/quickcalc
[reakontrol]: https://reakontrol.jantrid.net/
[syntherceptor]: https://syntherceptor.jantrid.net/
[your-medication-station]: https://ehuffman1706.github.io/YourMedicationStation/
[your-medication-station-source]: https://github.com/EHuffman1706/YourMedicationStation
[dev-acosta]: https://jamalmazrui.github.io/BlindDevelopers/#dev-acosta
[dev-adams]: https://jamalmazrui.github.io/BlindDevelopers/#dev-adams
[dev-apollaro]: https://jamalmazrui.github.io/BlindDevelopers/#dev-apollaro
[dev-arikan]: https://jamalmazrui.github.io/BlindDevelopers/#dev-arikan
[dev-arndt]: https://jamalmazrui.github.io/BlindDevelopers/#dev-arndt
[dev-bahram]: https://jamalmazrui.github.io/BlindDevelopers/#dev-bahram
[dev-barth]: https://jamalmazrui.github.io/BlindDevelopers/#dev-barth
[dev-biggs]: https://jamalmazrui.github.io/BlindDevelopers/#dev-biggs
[dev-bishop]: https://jamalmazrui.github.io/BlindDevelopers/#dev-bishop
[dev-boyer]: https://jamalmazrui.github.io/BlindDevelopers/#dev-boyer
[dev-bracey]: https://jamalmazrui.github.io/BlindDevelopers/#dev-bracey
[dev-breitenfeldt]: https://jamalmazrui.github.io/BlindDevelopers/#dev-breitenfeldt
[dev-campbell]: https://jamalmazrui.github.io/BlindDevelopers/#dev-campbell
[dev-curran]: https://jamalmazrui.github.io/BlindDevelopers/#dev-curran
[dev-dash]: https://jamalmazrui.github.io/BlindDevelopers/#dev-dash
[dev-dessolis]: https://jamalmazrui.github.io/BlindDevelopers/#dev-dessolis
[dev-doise]: https://jamalmazrui.github.io/BlindDevelopers/#dev-doise
[dev-erven]: https://jamalmazrui.github.io/BlindDevelopers/#dev-erven
[dev-ford]: https://jamalmazrui.github.io/BlindDevelopers/#dev-ford
[dev-ganesh]: https://jamalmazrui.github.io/BlindDevelopers/#dev-ganesh
[dev-garaventa]: https://jamalmazrui.github.io/BlindDevelopers/#dev-garaventa
[dev-gebhard]: https://jamalmazrui.github.io/BlindDevelopers/#dev-gebhard
[dev-gillespie]: https://jamalmazrui.github.io/BlindDevelopers/#dev-gillespie
[dev-godfrey]: https://jamalmazrui.github.io/BlindDevelopers/#dev-godfrey
[dev-gordon]: https://jamalmazrui.github.io/BlindDevelopers/#dev-gordon
[dev-hartgen]: https://jamalmazrui.github.io/BlindDevelopers/#dev-hartgen
[dev-henter]: https://jamalmazrui.github.io/BlindDevelopers/#dev-henter
[dev-jones-vashaun]: https://jamalmazrui.github.io/BlindDevelopers/#dev-jones-vashaun
[dev-kadlik]: https://jamalmazrui.github.io/BlindDevelopers/#dev-kadlik
[dev-karaca]: https://jamalmazrui.github.io/BlindDevelopers/#dev-karaca
[dev-dlee]: https://jamalmazrui.github.io/BlindDevelopers/#dev-dlee
[dev-jlee]: https://jamalmazrui.github.io/BlindDevelopers/#dev-jlee
[dev-leiby]: https://jamalmazrui.github.io/BlindDevelopers/#dev-leiby
[dev-louis]: https://jamalmazrui.github.io/BlindDevelopers/#dev-louis
[dev-lovely]: https://jamalmazrui.github.io/BlindDevelopers/#dev-lovely
[dev-malykh]: https://jamalmazrui.github.io/BlindDevelopers/#dev-malykh
[dev-mazrui]: https://jamalmazrui.github.io/BlindDevelopers/#dev-mazrui
[dev-meddaugh]: https://jamalmazrui.github.io/BlindDevelopers/#dev-meddaugh
[dev-meloy]: https://jamalmazrui.github.io/BlindDevelopers/#dev-meloy
[dev-merren]: https://jamalmazrui.github.io/BlindDevelopers/#dev-merren
[dev-moodley]: https://jamalmazrui.github.io/BlindDevelopers/#dev-moodley
[dev-morad]: https://jamalmazrui.github.io/BlindDevelopers/#dev-morad
[dev-mosen]: https://jamalmazrui.github.io/BlindDevelopers/#dev-mosen
[dev-mulcahy]: https://jamalmazrui.github.io/BlindDevelopers/#dev-mulcahy
[dev-nalbant]: https://jamalmazrui.github.io/BlindDevelopers/#dev-nalbant
[dev-perry]: https://jamalmazrui.github.io/BlindDevelopers/#dev-perry
[dev-polykanine]: https://jamalmazrui.github.io/BlindDevelopers/#dev-polykanine
[dev-raman]: https://jamalmazrui.github.io/BlindDevelopers/#dev-raman
[dev-riemer]: https://jamalmazrui.github.io/BlindDevelopers/#dev-riemer
[dev-salsiccia]: https://jamalmazrui.github.io/BlindDevelopers/#dev-salsiccia
[dev-samy]: https://jamalmazrui.github.io/BlindDevelopers/#dev-samy
[dev-shaikh]: https://jamalmazrui.github.io/BlindDevelopers/#dev-shaikh
[dev-spivey]: https://jamalmazrui.github.io/BlindDevelopers/#dev-spivey
[dev-stirland]: https://jamalmazrui.github.io/BlindDevelopers/#dev-stirland
[dev-teh]: https://jamalmazrui.github.io/BlindDevelopers/#dev-teh
[dev-temm]: https://jamalmazrui.github.io/BlindDevelopers/#dev-temm
[dev-toth]: https://jamalmazrui.github.io/BlindDevelopers/#dev-toth
[dev-tu]: https://jamalmazrui.github.io/BlindDevelopers/#dev-tu
[dev-tupy]: https://jamalmazrui.github.io/BlindDevelopers/#dev-tupy
[dev-wallace]: https://jamalmazrui.github.io/BlindDevelopers/#dev-wallace
[dev-williams]: https://jamalmazrui.github.io/BlindDevelopers/#dev-williams
[app-2htm-setup]: https://github.com/JamalMazrui/2htm/releases/latest/download/2htm_setup.exe
[bookfido-setup]: https://github.com/JamalMazrui/bookFido/releases/latest/download/bookFido_setup.exe
[dbdo-setup]: https://github.com/JamalMazrui/DbDo/releases/latest/download/DbDo_setup.exe
[edsharp-setup]: https://github.com/JamalMazrui/EdSharp/releases/latest/download/EdSharp_Setup.exe
[extcheck-setup]: https://github.com/JamalMazrui/extCheck/releases/latest/download/extCheck_setup.exe
[filedir-setup]: https://github.com/JamalMazrui/FileDir/releases/latest/download/FileDir_setup.exe
[homerdev-zip]: https://github.com/JamalMazrui/HomerDev/archive/main.zip
[homerscribe-setup]: https://github.com/JamalMazrui/HomerScribe/releases/latest/download/HomerScribe_setup.exe
[homerview-setup]: https://github.com/JamalMazrui/HomerView/releases/latest/download/HomerView_setup.exe
[urlcheck-setup]: https://github.com/JamalMazrui/urlCheck/releases/latest/download/urlCheck_setup.exe
[urlfido-setup]: https://github.com/JamalMazrui/urlFido/releases/latest/download/urlFido_setup.exe
[tifloacosta-source]: https://github.com/TifloAcosta/tifloacosta-app
[weatherfast-source]: https://github.com/kellylford/WeatherFast
[sports-scores-windows]: https://theideaplace.net/category/sports/
[zedit-play]: https://play.google.com/store/apps/details?id=com.zerovisionlabs.zedit
[blind-developers]: https://jamalmazrui.github.io/BlindDevelopers/
[blind-authors]: https://jamalmazrui.github.io/BlindAuthors/
[blind-presenters]: https://jamalmazrui.github.io/BlindPresenters/
[blind-creators]: https://jamalmazrui.github.io/BlindCreators/
[cc-by-sa]: https://creativecommons.org/licenses/by-sa/4.0/
[phonon]: https://apps.apple.com/app/id6828988617
[dexedaccessible]: https://github.com/jhomme/dexedAccessible
[dev-homme]: https://jamalmazrui.github.io/BlindDevelopers/#dev-homme
[dev-huffman]: https://jamalmazrui.github.io/BlindDevelopers/#dev-huffman
[dev-yaser]: https://jamalmazrui.github.io/BlindDevelopers/#dev-yaser
