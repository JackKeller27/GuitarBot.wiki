### UI Items
- Supporting more time signatures (6/8, 2/2, etc).
- Building chords on-the-spot using music theory rules instead of from "Chords - Chords.csv" file.
  - After this is implemented, the midi preview code should utilize this algorithm instead of referencing "UI/chords/chords_dict.py".
- Supporting muted strumming ("x" strum input).

### Robot (Hardware) Items
- Adding the right arm for strumming.
- Supporting muted strumming.
- Enabling the GuitarBot to only strum specific notes (i.e. top 4 strings, bottom 3 strings, etc).  
- Allowing the GuitarBot to play picking patterns (this may include modifying the UI to allow the user to specify this, maybe a separate "tabs" page). Alternatively, the picking could be based on user-selected strum patterns or up to the GuitarBot to improvise.

### General Items
- Any unused files and directories should be removed from the repository to prevent confusion and improve organization.
- Add Python Docstrings to code in order to better document classes and functions (this especially pertains to the UI directory).