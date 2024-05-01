### General Items
- Remove unused files and directories from the repository to prevent confusion and improve organization.
- Add Python Docstrings to code in order to better document classes and functions (this especially pertains to the UI directory).
- Create a shell script which opens the UI (runs main.py) and runs the receiver script (arm_list_receiver.py) automatically.

### UI Items
- Add repeat icon above sections in the song builder to allow the user to easily repeat or loop a section. 
- Support more time signatures (6/8, 2/2, etc).
- Build chords on-the-spot using music theory rules instead of from "Chords - Chords.csv" file.
  - After this is implemented, the midi preview code should utilize this algorithm instead of referencing "UI/chords/chords_dict.py".
- Support muted strumming ("x" strum input).

### Robot (Hardware) Items
- Add the right arm for strumming.
- Support muted strumming.
- Enable the GuitarBot to only strum specific notes (i.e. top 4 strings, bottom 3 strings, etc).  
- Allow the GuitarBot to play picking patterns (this may include modifying the UI to allow the user to specify this, maybe a separate "tabs" page). Alternatively, the picking could be based on user-selected strum patterns or up to the GuitarBot to improvise.