# Welcome to the Git Repo of the YANK Task!
The **YANK task** is a grip-force-controlled obstacle-avoidance paradigm that contrasts rapid force production (**positive yank**) and rapid force reduction (**negative yank**) under comparable visuomotor demands, within a single event-related fMRI-compatible design. Grip force is continuously quantified on every trial, and wall positions can be adaptively personalised per participant so that task difficulty is matched across individuals and transition directions.


![Project logo](Images/Figure1.jpg)
Figure demonstrating the main elements of the task. **A** A countdown indicates the start of the trial. **B** The avatar moves automatically from left to right. The vertical position is manually controlled by the subject by producing grip force. **C** Rapid force production (**positive yank**) is manipulated by making the left gap smaller. **D** Rapid force reduction (**negative yank**) is manipulated by making the right gap smaller. **E** Collision with any obstacles ends the trial immeadiately. **F** A failure screen is shown. **G** Collision with the goal (Pizza) successfully ends the trial. **H** The number of successfully collected Pizzas is shown.  


## Hardware and software
 
- **Presentation software:** Python 3.13.3, [Pygame](https://www.pygame.org/) 2.6.1, presented at 1920×1080.
- **Personalisation (outside scanner):** [Vernier Go Direct](https://www.vernier.com/manuals/gdx-hd/) grip-force device (strain-gauge, isometric), sampled at 50 Hz, streamed via USB.
- **fMRI acquisition (in scanner):** MR-compatible [Current Designs Grip Force Bimanual](https://www.curdes.com/mainforp/responsedevices/variabledevices/hhsc-2x1-grfc.html) device (spring-loaded, mechanically compliant), sampled at 180 Hz, interfaced via a Current Designs Birch Optical Interface Unit.

## Installation

We highly recommend installing the required packages in a virtual environment (YANK_Env), so that the python packages are not globally installed. 
    The requiered packages are stored in the requirements.txt file. If there are problems with library versions contact Robert Lubomierski for an updated list of installed libraries. 

```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
pip install -r requirements.txt
```
 

## Usage

For starting the calibration on a Windows machine:
```bash
call YANK_Env\Scripts\activate.bat
python Calibration_Yank_Task.py
```

For starting the MRI task on a Windows machine:
```bash
call YANK_Env\Scripts\activate.bat
python MRI_Yank_Task.py
```


## Citation
 
If you use this task, please cite:
 
> Lubomierski, R., Dzialas, V., Zaalouki, S., & van Eimeren, T. (2026). YANK: An adaptive fMRI paradigm of direction-specific, time-critical grip-force transitions. Brain Research Bulletin, 246, 112171. https://doi.org/10.1016/j.brainresbull.2026.112171
 
## Authors
 
Robert Lubomierski, Verena Dzialas and Thilo van Eimeren conceived and developed the YANK task.
 
## License
 
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
 
## Acknowledgements
 
We thank the DoMoCo Team and the CCF Neuro-MRT Team for their technical support.
