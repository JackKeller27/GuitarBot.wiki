### Purpose Statement
The GuitarBot project seeks to create a robot plays the guitar in a musical, expressive, and unique way. A person can interact with the GuitarBot through an intuitive, straightforward user interface. The UI allows the user to input chords and strum patterns, which is largely based on Ultimate Guitar and other popular sites' representations of common guitar music. Songs are organized into different sections such as verse, chorus, etc. The user can arrange these sections in any particular order to build their song. This approach is modeled after the structure of most contemporary pop songs. The interface is intentionally designed to be easy to use for people who may have very little or no formal music theory knowledge. 

The GuitarBot can serve as a practice tool for guitar players, accompaniment for singer-songwriters, or even provide handicapped people with a physical means to interact with a guitar and create music.

### Project Structure
#### Overview
The project is divided into two main components: hardware, which consists of the pressing/sliding motors, strumming arm, and the motor controller, and software, which includes the user interface and code to send commands to the robot controller. Of course, there is also the guitar itself, along with the guitar stand. On the user facing side, all code is written in Python. The robot controller is programmed in Arduino code (C++).

#### User Interface
The GuitarBot UI is programmed in Python and utilizes Tkinter, which is Python's default GUI library. The UI follows the Model-View-Controller (MVC) design pattern, which is a popular framework for designing user-facing applications. For background on the MVC design pattern, follow this [link](https://www.codecademy.com/article/mvc). Additionally, while building our UI, we drew heavy inspiration from this specific [tutorial](https://nazmul-ahsan.medium.com/how-to-organize-multi-frame-tkinter-application-with-mvc-pattern-79247efbb02b). The Mockplus tool was used to create a mockup of the interface before it was coded (see original mockup [here](https://rp2.mockplus.com/editor/B9AxMV4zv/Bfv9UVaHsx)).

<img width="1435" alt="UI screenshot" src="https://github.com/JackKeller27/GuitarBot/assets/92999911/223cee12-43ad-47a6-9f03-382c87cf0c7a">