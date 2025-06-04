A list of all engine variables I found in SCUMM 6. Some have been found by
descumming the DOTT scripts, but some might still be missing. On the other
hand, ScummVM wouldn't support them yet, so for now they wouldn't be very
useful.

## Input

### VAR\_KEYPRESS @ 0

Not sure if this one is really used in v6.

### VAR\_USERPUT @ 53

Set if user input is enabled.

### VAR\_CUTSCENEEXIT\_KEY @ 24, VAR\_RESTART\_KEY @ 42, VAR\_PAUSE\_KEY @ 43, VAR\_MAINMENU\_KEY @ 50, VAR\_TALKSTOP\_KEY @ 57

Sets the "special" key mappings.

### VAR\_VIRT\_MOUSE\_X @ 20, VAR\_VIRT\_MOUSE\_Y @ 21

Coordinates of the mouse pointer in virtual resolution.

### VAR\_MOUSE\_X @ 44, VAR\_MOUSE\_Y @ 45

Coordinates of the mouse pointer in absolute resolution.

### VAR\_LEFTBTN\_HOLD @ 74, VAR\_RIGHTBTN\_HOLD @ 75

### VAR\_CURSORSTATE @ 52

Set if the cursor is visible.

## Actors

### VAR\_EGO @ 1

All the "ego" functions use the actor found in this variable.

### VAR\_NUM\_ACTOR @ 8

The number of actor in the game ??

### VAR\_ACTOR\_RANGE\_MIN @ 15, VAR\_ACTOR\_RANGE\_MAX @ 16

### VAR\_WALKTO\_OBJ @ 38

Set to the object the ego is walking toward during startRoomWithEgo().

## Camera, view

### VAR\_CAMERA\_POS\_X @ 2

X coordinate of the camera (in the virtual resolution).

### VAR\_CAMERA\_MIN\_X @ 17, VAR\_CAMERA\_MAX\_X @ 18

If the camera is outside of this range it is panned back to this range.
When setting the camera position it is clamped to this range.

### VAR\_CAMERA\_FAST\_X @ 26

If this is non zero the camera will just jump to its destination instead of
panning.

### VAR\_VIDEOMODE @ 49

## Messages and charset

### VAR\_HAVE\_MSG @ 3

True if a message is beeing displayed ??

### VAR\_TALK\_ACTOR @ 25

The actor who's currently talking ??

### VAR\_CHARINC @ 37

Display time per character. Each message is displayed
60+num\_char\*VAR\_CHARINC ticks. It defaults to 3, but can be changed by
the user at run time with the subtitle speed key (- and +).

### VAR\_NOSUBTITLES @ 60

Subtitles disabled ??

## Room

### VAR\_ROOM @ 4

The current room.

### VAR\_ROOM\_RESOURCE @ 22

The currently loaded room. Usely it's the same as VAR\_ROOM. However when
in a mapped room (with id >= 0x80) this variable reflect the real room, not
the mapped one.

### VAR\_ROOM\_WIDTH @ 41, VAR\_ROOM\_HEIGHT @ 54

The room dimensions.

### VAR\_ROOM\_FLAG @ 70

Apparently this is set when a game state was loaded.

### VAR\_NEW\_ROOM @ 72

This is set to the new room right before running an exit script.

## Scripts

### VAR\_OVERRIDE @ 5

Set to 1 if inside an override block when the user has skipped a cutscene.

### VAR\_CAMERA\_SCRIPT @ 27

Script called when the camera has been moved.

### VAR\_PRE\_ENTRY\_SCRIPT @ 28, VAR\_POST\_ENTRY\_SCRIPT @ 29

Script called before/after the room entry script.

### VAR\_PRE\_EXIT\_SCRIPT @ 30, VAR\_POST\_EXIT\_SCRIPT @ 31

Script called before/after the room exit script.

### VAR\_VERB\_SCRIPT @ 32

Script to handle low level user input from the mouse, keyboard, etc.

### VAR\_SENTENCE\_SCRIPT @ 33

Script to handle sentences passed to the doSentence() instruction.

### VAR\_INVENTORY\_SCRIPT @ 34

Script handling inventory related changes.

### VAR\_CUTSCENE\_START\_SCRIPT @ 35, VAR\_CUTSCENE\_END\_SCRIPT @ 36

Script run before/after a cutscene.

### VAR\_GUI\_ENTRY\_SCRIPT @ 61, VAR\_GUI\_EXIT\_SCRIPT @ 62

Script run before showing the GUI menu and after closing it. It's not run
for room 0.

### VAR\_GAME\_LOADED @ 71

Set to 201 when the game has been saved and to 203 when it's loaded. Note
that this variable is reset at each frame, so it's only set for the frame
right after the save/load.

## Timers

### VAR\_TMR\_1 @ 11, VAR\_TMR\_2 @ 12, VAR\_TMR\_3 @ 13, VAR\_TMR\_4 @ 47

These variables simply track the time in units of 15ms. The scripts can
reset them anytime. Their value is only increased once for each frame.

### VAR\_TIMER\_NEXT @ 19

Set the duration of a game frame in unit of 15ms. So 1 gives 66.6 fps, 2
gives 33.3 fps, etc. DOTT typically uses 6, which is 11.1 fps.

### VAR\_TIMER @ 45

This can be used to alter the speed of the palette cycles. Normally the
cycle's counters are increased by the value of VAR\_TIMER\_NEXT at each
frame. But if VAR\_TIMER is greater, then its value is used instead.

## Sound and music

### VAR\_MUSIC\_TIMER @ 14

### VAR\_LAST\_SOUND @ 23

### VAR\_SOUNDCARD @ 48

### VAR\_SOUNDRESULT @ 56, VAR\_SOUNDPARAM @ 64, VAR\_SOUNDPARAM2 @ 65, VAR\_SOUNDPARAM3 @ 66

Probably part of the imuse interface.

## Utils

### VAR\_RANDOM\_NR @ 118

Last value returned by getRandomNumber() ?

### VAR\_TIMEDATE\_YEAR @ 119, VAR\_TIMEDATE\_HOUR @ 125, VAR\_TIMEDATE\_MINUTE @ 126, VAR\_TIMEDATE\_DAY @ 128, VAR\_TIMEDATE\_MONTH @ 129

Return value of getDateTime()

### VAR\_GAME\_VERSION @ 122

This value is set in the game saves. If the value in a save file doesn't
match the current one, the GUI displays "WARNING... old savegame" instead
of its name, and the engine refuses to load it.

## System info

### VAR\_MACHINE\_SPEED @ 6

The machine speed. It probably has no real meaning in ScummVM.

### VAR\_V6\_SOUNDMODE @ 9

Dunno what this is supposed to be, or if ScummVM uses it.

### VAR\_CURRENTDRIVE @ 10

Probably the currently used drive on MS systems.

### VAR\_DEBUGMODE @ 39

Set to the debug level ??

### VAR\_HEAPSPACE @ 40

Available size of the heap ?? Probably meaningless with ScummVM.

### VAR\_FIXEDDISK @ 51

Running from harddisk ??

### VAR\_MOUSEPRESENT @ 67

Again one has to wonder if ScummVM implements this kind of stuff.

### VAR\_MEMORY\_PERFORMANCE @ 68, VAR\_VIDEO\_PERFORMANCE @ 69

Or this ??

### VAR\_V6\_EMSSPACE @ 76

Size of the EMS memory under DOS.

## GUI

These are currently not used by ScummVM, sadly. Hopefully that will change.
 All the variables must point to an array holding a string. In ScummC these
 are declared as array so one just needs to assign a string to them. Note
that some of the strings must contain some printf escapes.

### VAR\_GAME\_DISK\_MSG @ 90

Asking for another game disk: "Insert disk %c and click."

### VAR\_OPEN\_FAILED\_MSG @ 91

Failed to open a file: "Failed to open %s, (%c%d)."  
Dunno what the %c%d are for, probably some debug stuff.

### VAR\_READ\_ERROR\_MSG @ 92

Read error: "Read error on disk %c, (%c%d)."  
The first %c is most probably for the DOS drive and %c%d the same as for
the open failed message.

### VAR\_PAUSE\_MSG @ 93

Obviously something like: "Game paused. Press space to continue."

### VAR\_RESTART\_MSG @ 94, VAR\_QUIT\_MSG @ 95

Asking if the user wants to restart/quit: "Do you really want to quit ? (Y/N)Y"  
The GUI doesn't display the last character, it indicates the "yes"
character.

### VAR\_SAVE\_BTN @ 96, VAR\_LOAD\_BTN @ 97, VAR\_PLAY\_BTN @ 98, VAR\_CANCEL\_BTN @ 99, VAR\_QUIT\_BTN @ 100, VAR\_OK\_BTN @ 101

Text for the GUI buttons.

### VAR\_SAVE\_DISK\_MSG @ 102, VAR\_ENTER\_NAME\_MSG @ 103, VAR\_NOT\_SAVED\_MSG @ 104, VAR\_NOT\_LOADED\_MSG @ 105

Various error and confirmation messages shown in the GUI: "Insert your save
 disk", "Enter a name", "Game NOT saved", "Game NOT loaded".

### VAR\_SAVE\_MSG @ 106, VAR\_LOAD\_MSG @ 107

Message shown when loading/saving: "Saving '%s'", "Loading '%s'".

### VAR\_SAVE\_MENU\_TITLE @ 108, VAR\_LOAD\_MENU\_TITLE @ 109, VAR\_MAIN\_MENU\_TITLE @ 117

Titles of the 3 menu from the GUI: "What do you want?", "Save game", "Load game".

### VAR\_GUI\_COLORS @ 110

This is an array defining the colors used in the GUI. DOTT allocates an
array of 50 elements for this. The following entries in the array are
known:

* 02: menu title text
* 04: menu background
* 05: button text
* 06: clicked button text
* 07: clicked button background
* 09: arrows and filenames background
* 10: filenames text
* 11: clicked filenames text
* 12: clicked arrows and filenames background
* 13: main menu top border
* 14: main menu bottom border
* 15: main menu left border
* 16: main menu right border
* 17: buttons top border and the filenames box bottom border
* 18: buttons bottom border and the filenames box top border
* 19: buttons left border and the filenames box right border
* 20: buttons right border and the filenames box left border
* 25: message (pause, quit and restart) text
* 26: message background
* 27: message top border
* 28: message bottom border
* 29: message left border
* 30: message right border
* 31: internal error text color
* 32: internal error background
* 33: internal error top border
* 34: internal error bottom border
* 35: internal error left border
* 36: internal error right border
* 37: debug menu (room, var, boot param) text
* 38: debug menu background
* 39: debug menu top border
* 40: debug menu bottom border
* 41: debug menu left border
* 42: debug menu right border

### VAR\_DEBUG\_PASSWORD @ 111

This array defines the password to activate the debug mode. If this array
is not defined, the debug mode can not be enabled. If it contains a zero
length string then no password is needed. The password must be relative to
'c'; the simplest way is to do something like this:

```
  VAR\_DEBUG\_PASSWORD[0] = "mypassword";
  for(i = 0 ; VAR\_DEBUG\_PASSWORD[i] != 0 ; i++)
    VAR\_DEBUG\_PASSWORD[i] = VAR\_DEBUG\_PASSWORD[i] - 'c';
```

## What are these?

### VAR\_ME @ 7

### VAR\_FADE\_DELAY @ 59
