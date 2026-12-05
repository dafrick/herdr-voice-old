# Spec Delta

## Purpose

Defines how transcribed text reaches the terminal the person was dictating into: which terminal that
is, the guarantee that nothing is ever submitted, and what happens when that terminal changed.

## ADDED Requirements

### Requirement: Target is captured at start
The system SHALL record the focused terminal when a dictation starts and SHALL deliver the result only to
that terminal, regardless of where focus is when transcription finishes.

#### Scenario: Focus moved during transcription
- **GIVEN** a dictation started in terminal t3
- **WHEN** the person focuses terminal t5 before transcription finishes
- **THEN** the text is inserted into t3, not t5

### Requirement: Text is never submitted
The system SHALL insert dictated text without pressing Enter or any other submit key, and SHALL NOT use
any herdr or herdr-core operation that submits.

#### Scenario: Agent input box
- **GIVEN** the target terminal runs a coding agent waiting for input
- **WHEN** a dictation is inserted
- **THEN** the text appears in the agent's input and the agent has not received a message

### Requirement: Inserted text is a paste
The system SHALL deliver text as a single bracketed paste when the target program has enabled bracketed
paste mode, so multi-line dictation stays one draft.

#### Scenario: Multi-line text
- **GIVEN** the target program has bracketed paste enabled
- **WHEN** the transcript contains a line break
- **THEN** the program receives one paste containing both lines and nothing is submitted

### Requirement: Multi-line text requires bracketed paste
When the target program has not enabled bracketed paste mode, the system SHALL type single-line text as
plain input and SHALL NOT type text containing a line break, because the break would act as Enter. It SHALL
keep such text and tell the person instead.

#### Scenario: Single line without bracketed paste
- **GIVEN** the target program has not enabled bracketed paste
- **WHEN** a one-line transcript is inserted
- **THEN** the text is typed and nothing is submitted

#### Scenario: Multiple lines without bracketed paste
- **GIVEN** the target program has not enabled bracketed paste
- **WHEN** a transcript containing a line break finishes
- **THEN** nothing is typed, the text is kept and the person can copy it

### Requirement: Control characters are removed
The system SHALL remove control characters other than newline and tab from the text before insertion, so
a transcript or a replacement rule cannot inject escape sequences or end the paste early.

#### Scenario: Escape in a replacement rule
- **GIVEN** a replacement rule produces text containing ESC
- **WHEN** it is inserted
- **THEN** the ESC character is not sent to the terminal

### Requirement: Size limit
The system SHALL refuse to insert text larger than 64 KiB and SHALL keep it for copying instead.

#### Scenario: Oversized result
- **GIVEN** a transcript larger than 64 KiB
- **THEN** nothing is inserted and the text is kept

### Requirement: Missing target keeps the text
The system SHALL keep the text and tell the person, instead of inserting elsewhere, when the target terminal
has exited, no longer exists or cannot be reached.

#### Scenario: Terminal exited
- **GIVEN** the target terminal exited during transcription
- **WHEN** transcription finishes
- **THEN** nothing is inserted anywhere and the person is told the text can be copied

### Requirement: Remote terminals
The system SHALL insert into terminals on other machines when herdr-core can reach them by address, with
the same no-submit and sanitising guarantees as local terminals.

#### Scenario: Terminal on a joined machine
- **GIVEN** the target terminal is `box/t7` on a machine herdr-core is connected to
- **WHEN** a dictation finishes
- **THEN** the text is pasted into `box/t7` without Enter
