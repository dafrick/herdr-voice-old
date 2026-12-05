# Spec Delta

## Purpose

Defines the life of one dictation: how it starts, stops, gets cancelled or times out, which states it
moves through, and how the person gets the last result back.

## ADDED Requirements

### Requirement: Toggle starts and stops a dictation
The system SHALL start recording when the person toggles dictation while idle, and stop recording and
begin transcription when they toggle again while recording.

#### Scenario: Start from idle
- **GIVEN** no dictation is active and a terminal pane is focused
- **WHEN** the person toggles dictation
- **THEN** recording starts within 500 ms and the state becomes `recording`

#### Scenario: Stop while recording
- **GIVEN** a dictation is `recording`
- **WHEN** the person toggles dictation
- **THEN** recording stops and the state becomes `transcribing`

### Requirement: Starting requires a terminal target
The system SHALL refuse to start a dictation when no terminal is focused, and SHALL tell the person why.

#### Scenario: No terminal focused
- **GIVEN** the focused pane holds no terminal
- **WHEN** the person toggles dictation
- **THEN** no recording starts and the person sees "Focus a terminal to dictate"

### Requirement: Only one dictation at a time
The system SHALL run at most one dictation per user session. A start request while one is active SHALL
be treated as a stop (toggle) or rejected (explicit start).

#### Scenario: Second start while transcribing
- **GIVEN** a dictation is `transcribing`
- **WHEN** a start is requested
- **THEN** no new recording starts and the person is told a dictation is in progress

### Requirement: Cancel discards a dictation
The system SHALL let the person cancel a dictation while it is recording or transcribing. A cancelled
dictation SHALL insert nothing, even if transcription finishes afterwards.

#### Scenario: Cancel during transcription
- **GIVEN** a dictation is `transcribing`
- **WHEN** the person cancels
- **THEN** the state becomes `idle`, nothing is inserted and no result is kept

### Requirement: Recording limit
The system SHALL stop recording automatically at the configured limit (default 5 minutes) and
transcribe what was captured. It SHALL warn the person 30 seconds before the limit.

#### Scenario: Limit reached
- **GIVEN** a dictation has been recording for the configured limit
- **THEN** recording stops, the captured audio is transcribed and inserted as for a manual stop

#### Scenario: Warning before the limit
- **GIVEN** a dictation is recording
- **WHEN** 30 seconds remain before the limit
- **THEN** the person is notified once

### Requirement: Observable session state
The system SHALL expose the current state (`idle`, `recording`, `transcribing`, `inserting`, `error`),
the elapsed recording time and the outcome of the last dictation, so the UI can show them without
polling the helper on a timer.

#### Scenario: State change is published
- **WHEN** a session moves from `recording` to `transcribing`
- **THEN** the published state reflects `transcribing` within 250 ms

### Requirement: Silence produces no result
The system SHALL end a dictation without inserting anything when the recording contains no speech, and
SHALL tell the person.

#### Scenario: Silent recording
- **GIVEN** the person records only silence
- **WHEN** they stop
- **THEN** nothing is inserted and the person sees "No speech detected"

### Requirement: Last result is recoverable
The system SHALL keep the text of the last completed dictation, in memory or private runtime storage only,
until it is cleared, replaced or the user session ends. The person SHALL be able to copy it or insert it
again into the original terminal.

#### Scenario: Retry after a failed insert
- **GIVEN** the last dictation could not be inserted
- **WHEN** the person chooses "Insert again" while the original terminal is focused
- **THEN** the kept text is inserted into that terminal

#### Scenario: Clear
- **WHEN** the person clears the last result
- **THEN** the kept text is deleted and "Insert again" and "Copy" are unavailable

### Requirement: Helper failures leave a clean state
The system SHALL return to `idle` or `error` with a visible message when recording, transcription or
the helper itself fails, and SHALL release the microphone.

#### Scenario: Microphone unavailable
- **GIVEN** no input device can be opened
- **WHEN** the person toggles dictation
- **THEN** the state becomes `error`, the message names the problem and the next toggle can try again
