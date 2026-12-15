# Spec Delta

## Purpose

Defines what the person sees and uses inside herdr-app to dictate: the status control, the key and
palette commands, notifications, the result and settings popup, and first-run setup.

## ADDED Requirements

### Requirement: Status control
The system SHALL show a compact control in the layout's status area with the current state: a dictate button
when idle, a stop button with elapsed and maximum time while recording, a busy indication while transcribing
or inserting, and a cancel button while a dictation is active.

#### Scenario: Recording display
- **GIVEN** a dictation has been recording for 65 seconds with a 5 minute limit
- **THEN** the control shows a stop button labelled with `01:05 / 05:00` and a cancel button

#### Scenario: Idle display
- **GIVEN** no dictation is active
- **THEN** the control shows a dictate button and a menu button, and no cancel button

### Requirement: Keyboard toggle
The system SHALL provide a toggle command that a key in `keys.json` can bind, and SHALL ship a suggested
binding that does not replace a key the person already uses.

#### Scenario: Toggle by key
- **GIVEN** the suggested key is bound and a terminal is focused
- **WHEN** the person presses it twice with speech in between
- **THEN** a dictation starts on the first press and stops on the second

#### Scenario: Key already taken
- **GIVEN** the person's `keys.json` already binds the suggested key
- **WHEN** the mod is installed
- **THEN** their binding is kept and the install instructions say which key to choose instead

### Requirement: Palette entries
The system SHALL add command palette entries to toggle dictation, cancel it, and open the herdr-voice popup.

#### Scenario: From the palette
- **WHEN** the person opens the palette and types "dictate"
- **THEN** the toggle entry is offered and running it toggles dictation

### Requirement: Outcome notifications
The system SHALL show a herdr-app notification when a dictation ends without inserting text (cancelled, no
speech, target gone, insertion refused, error), naming what happened and what the person can do. A successful
insert SHALL NOT show a notification.

#### Scenario: Target gone
- **WHEN** a dictation finishes after its terminal exited
- **THEN** a notification says the terminal is gone and offers to open the popup to copy the text

### Requirement: Result and settings popup
The system SHALL provide a popup with the last result (copy, copy without replacements, insert again, clear),
model and language selection, the vocabulary list, replacement rules and the recording limit. Settings SHALL be
saved on request and apply to the next dictation.

#### Scenario: Edit vocabulary
- **WHEN** the person adds a term in the popup and saves
- **THEN** the next dictation uses the updated list

#### Scenario: Settings locked while active
- **GIVEN** a dictation is active
- **THEN** the save button is disabled and says settings apply once the dictation ends

### Requirement: Helper setup
The system SHALL detect a missing, unrunnable or incompatible helper, or a missing model, and SHALL show
setup guidance in the control and popup instead of failing silently.

#### Scenario: Helper not installed
- **GIVEN** the helper is not on PATH
- **THEN** the control shows "Set up dictation", and the popup explains how to install the helper

#### Scenario: Helper too old
- **GIVEN** the installed helper reports an older protocol version than the mod needs
- **THEN** the control shows setup guidance naming the required version

### Requirement: No idle polling
The system SHALL update the control from published state changes and SHALL NOT start a process on a fixed timer
while idle.

#### Scenario: Idle for an hour
- **GIVEN** no dictation is started for an hour
- **THEN** the mod has started no helper process during that hour
