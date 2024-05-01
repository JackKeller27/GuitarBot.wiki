Descriptions of all the relevant files and directories in the project are below.

#### Root Directory
<img width="200" alt="Project directory" src="https://github.com/JackKeller27/GuitarBot/assets/92999911/6ea07b62-f545-4088-a6d6-9ef1677e66fb">

`/environment/`: Python environment configuration files. Contains `environment.yml` which can be used to build a Conda environment for the project (see `README.md` for instructions) along with screenshots of the environment configuration process in VSCode.

`/xarm/`: Python SDK which interacts with the Xarm robot. See [source code](https://github.com/xArm-Developer/xArm-Python-SDK).

`/arm_list_receiver.py`: receives the UDP messages sent from the UI when the user clicks the "Send" button, parses the user's input data into instructions (trajectories) for the robot controller, and forwards the parsed data to the robot controller. This script should be running in the background while the UI is running in order to successfully receive the UI messages.

`/Chords - Chords.csv`: chord library which contains the name, type, inversion number, and fretting positions for each chord.

`/Alternate_Chords.csv`: alternate chord library which contains the name, type, inversion number, and fretting positions for each chord. Alternate chords are optimized for specific demos.

`/GuitarBotUDP.py`: contains functions to send UDP messages containing movement instructions to the left and right arms.

`/RobotControllerAmit.py`: contains code to send trajectories and movement instructions to the robot controller (hardware).

`/README.md`: describes the project and contains instructions for Conda environment setup.

#### GuitarBot2023Files
<img width="200" alt="GuitarBot2023Files directory" src="https://github.com/JackKeller27/GuitarBot/assets/92999911/d7fdf367-163c-4fb1-af9d-685d187cccfa">

`/GuitarBot2023Files/`: contains Python and Arduino (C++) code which powers the robot controller and controls the left arm's pressers and sliders.

#### Parsing
<img width="197" alt="parsing directory" src="https://github.com/JackKeller27/GuitarBot/assets/92999911/9418c563-cf45-4958-a9b0-e031ac019afe">

`/parsing/`: contains code to parse the raw chord and strum input data from the UI and convert it to trajectories and movement instructions that the robot controller can understand.
- `/guitar_cost/`: `optimize.py` defines an algorithm to calculate the cost of moving from one chord position to another and choose the most optimal fretting combination for the desired next chord. `notes.py` contains fret positions for different chords.
- `/ArmListParser.py`: this class relies on the optimization algorithm described above to parse chord and strum input data from the UI and convert it to instructions describing the strumming movements and most optimal fret positions for the GuitarBot to play.
- `/chord_selector.py`: contains the `find_lowest_cost_chord()` function which, given the current fret positions, calculates the most optimal fret positions to move to and play the next desired chord. Used in `ArmListParser.py`.

#### UI
<img width="197" alt="UI directory" src="https://github.com/JackKeller27/GuitarBot/assets/92999911/5636c187-8e12-4178-8180-c619b26b3bb1">

`/UI/`: contains all code for the user interface and various front-end services such as previewing a song. The UI follows the Model-View-Controller (MVC) framework and is built using Tkinter, which is Python's default GUI library.
- `/main.py`: run this script to start the UI. Instantiates the Model, View, Controller objects and opens the Tkinter application window.
- `/Model.py`: defines the `Model` class which stores all of the data contained in the UI. Anytime the `Controller` needs to access or send UI data, it references the model. 
- `/View.py`: defines the `View` class which is the actual Tkinter application. The view contains all of the windows, frames, and widgets which form the application.
- `/Controller.py`: defines the `Controller` class which serves as the bridge between the View and the Model. Defines all of the event bindings and event handlers for various widgets in the UI, such as buttons. References the model to send UI data to various services such as the UDP receiver or midi previewer. The `Controller` class is split up into different regions including "EventBindings", "KeyShortcuts", "EventHandlers", and "Helpers".

`UI/chords/`: contains `chord_dict.py` which is an alternatively formatted version of the chords library contained in "Chords - Chords.csv". Referenced by the midi preview service in `UI/preview/midi`. Eventually, the preview service should use the same chord optimization algorithm defined in the `/parsing/` module and this should be replaced. 

`UI/constants/`: contains functional specifications for the robot along with different UI dropdown options such as time signature, chord mode, and strum pattern. 

`UI/frames/`: contains all of the Tkinter frames which are compiled together in the `View` class to create the application window.

`UI/html/`: contains HTML files which define the "Help" and "Chord Notations" popup windows.

`UI/icons/`: contains images used to create various icons throughout the UI. 

`UI/messaging/`: contains the `ArmListSender.py` file defines the `ArmListSender` class which sends the user's chord and strum input to the `arm_list_receiver.py` script. The `udp_definitions.py` file has UDP IP address, port, and header information. To determine whether the UDP messages should be sent locally on the same computer or from one computer to the GuitarBot Linux computer, the `DESTINATION_IP` variable should be changed to either `LOCAL_UDP_IP` or `GUITARBOT_UDP_IP`, respectively.

`UI/models/`: contains data classes which are referenced by the `Model` class defined in `Model.py`. 'Section.py' defines the `Section` class which stores data describing a particular section such as a unique id, name, number of measures, strum pattern selection, and the chord (left arm) and strum (right arm) inputs.

`UI/preview/`: contains code for the preview service, which allows the user to hear what their song will sound like without actually sending the song to the GuitarBot to play. The song is played through a realistic VST plugin which can be integrated into a DAW such as GarageBand. The `/midi/` module contains the necessary code for this. `ParserToMIDI.py` defines functions which parse the raw chord and strum input from the UI to corresponding MIDI commands. `PluginIntegration.py` contains the `play_midi_with_plugin()` function which connects to the DAW's (currently configured to GarageBand) virtual MIDI port and sends the MIDI commands comprising the song. This function is used as a callback function when the user presses the preview audio icon on the UI. `midi_test_script.py` is simply a script used to test the virtual MIDI port connection. It is important to note that the Ample Sound Martin Guitar Lite VST (free download [here](https://www.amplesound.net/en/pro-pd.asp?id=7)) is used to play the midi commands, and the VST must be loaded into GarageBand as a software instrument track in order for the preview service to work. 
- `/midi/garageband/GarageBand.band` is the pre-configured GarageGand project file. 
- The `/old_preview_methods/` directory contains preview methods which were used before the VST plugin approach, including appending individual recordings of different chords together.

`UI/saving_loading/`: `JsonHelper.py` defines the `JsonHelper` class which contains the `write_song_to_json()` method for saving user inputted songs to a JSON file and the `load_song_from_json()` method for loading song data back into the UI from a JSON file.

`UI/songs/`: contains JSON files which store readable data describing user-created songs. A user can load a previously saved song back into the UI by clicking the "Load" button. 

`UI/vis_entities/`: `DraggableSectionLabel.py` contains the `DndHandler` and `DraggableSectionLabel` classes which define the underlying drag-and-drop framework used for the Song Builder and the draggable section labels themselves.