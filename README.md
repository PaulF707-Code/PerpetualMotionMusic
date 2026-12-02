# Android Portable Songwriting Workstation

## Vision

Create a portable Android-based music workstation focused on songwriting rather than sound design.

The application should allow complete songs to be created using:

- Pattern-based composition
- Song arrangement mode
- Realistic instrument sounds
- MIDI sequencing
- Portable touchscreen workflow
- Offline operation

The goal is to create a modern equivalent of devices such as the Yamaha QY70, but with contemporary hardware, a touchscreen interface, and higher-quality sounds.

---

# Design Principles

## Song First

The primary focus is composing complete songs.

The application is not intended to be:

- A synthesiser
- A DAW replacement
- A recording studio

Instead, it should optimise for:

- Writing ideas quickly
- Building complete arrangements
- Editing while travelling
- Playing back realistic instrument sounds

---

## Portability

The application must run comfortably on:

- Android tablets
- Android phones
- Foldable devices

No internet connection should be required after installation.

All projects should be saved locally.

---

## Efficient Workflow

Common tasks should require minimal interaction:

- Create pattern
- Record notes
- Duplicate pattern
- Add to song
- Edit arrangement
- Play song

The user should be able to compose an entire song without ever opening a complex settings screen.

---

# Architecture

## Song Layer

The highest level object.

A song contains:

- Metadata
- Patterns
- Track assignments
- Arrangement timeline
- Mixer settings

Example:

```text
Song
├─ Intro
├─ Verse
├─ Chorus
├─ Verse
├─ Chorus
├─ Bridge
├─ Chorus
└─ Outro
```

---

## Pattern Layer

Patterns contain musical events.

Each pattern has:

- Length
- Tempo override (optional)
- Track data
- Automation

Patterns should be reusable throughout the song.

Example:

```text
Pattern A
Verse Groove

Pattern B
Verse Variation

Pattern C
Chorus

Pattern D
Bridge
```

---

## Track Layer

Tracks represent instruments.

Each track contains:

- Instrument assignment
- Polyphony limit
- Volume
- Pan
- Mute state
- Solo state
- Effects send levels

Example:

```text
Track 1
Grand Piano

Track 2
Finger Bass

Track 3
Strings

Track 4
Drums
```

---

# Sequencer Features

## Pattern Editing

Support:

- Step entry
- Real-time recording
- Quantisation
- Copy and paste
- Transpose
- Velocity editing
- Length editing

---

## Piano Roll

Primary editing interface.

Features:

- Zoom
- Multi-note selection
- Drag editing
- Velocity display
- Automation lanes

---

## Song Arrangement Mode

Arrange patterns into complete songs.

Example:

```text
Intro     A1
Verse     A2 x4
Chorus    B1 x4
Verse     A2 x4
