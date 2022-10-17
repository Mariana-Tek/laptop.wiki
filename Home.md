## Intro

A short collection of tips/tricks related to the usage of the `laptop` repository and its `mac` script.

### Setting Meslo Font in Terminal/iTerm

The Starship prompt included in this laptop configuration relies heavily on a font with emoji support, in this case the script installs such a font for you automatically (called Meslo).

After successfully completing the baseline setup via the `mac` script in this repository, proceed with the following instructions:

See reference images for the visual steps for both Terminal/iTerm at the bottom of this document.

#### Terminal (Apple default application)

1. Open the default MacOS 'Terminal' application
2. Open 'Preferences' for 'Terminal'
3. Click on the 'Profile' tab in the 'Preferences' modal
4. Click on 'Change' for 'Font' (button to the right side of that 'row')
5. In the middle column of the font modal, called 'Family', select 'MesloLGL Nerd Font Mono'
6. Close the 'Fonts' modal and close out the 'Preferences' modal entirely

#### iTerm (installed 3rd-party terminal included in the `mac` script execution)

1. Open the 'iTerm' application
2. Open 'Preferences' for 'iTerm'
3. Click on the 'Profiles' tab in the 'Preferences' modal
4. Click on the 'Text' sub-menu item
5. At the bottom of the main modal area, click the font dropdown and select 'MesloLGL Nerd Font Mono'
6. Close the 'Preferences' modal entirely

### Installing NPM via NVM

Installing the commonly-used version of Node.js + NPM for our projects requires a bit of a workaround that may be non-obvious to those unfamiliar with M1 + Node compilation nuances.

To avoid compilation errors for Node.js at the version used in our Mariana Django project, 14.19.1 - you need to leverage the Rosetta translation layer.

The steps are provided below, along with reference images at the bottom of this document.

1. Open the 'Finder' application
2. Navigate to 'Applications'
3. Open the 'Utilities' directory
4. Find the 'Terminal' application, right-click on the application and select 'Duplicate'
5. Rename the newly copied 'Terminal' application to 'Rosetta Terminal'
6. After committing the change in name, right-click the 'Rosetta Terminal' application and select 'Get Info'
7. In the information modal, check 'Open using Rosetta'
8. Close out any existing 'Terminal' or 'Rosetta Terminal' applications
9. Open 'Rosetta Terminal' and type the word 'arch' confirming you see 'i386' instead of 'arm64'
10. If you do not see 'i386' returned, repeat the steps above confirming all steps taken were correct
11. If you so see 'i386', proceed with installation of `nvm` per the instructions current to their project, ensuring that all steps performed are done so within the 'Rosetta Terminal': [NVM - Installing and Updating](https://github.com/nvm-sh/nvm#installing-and-updating)
12. After successfully installing `nvm`, close out of the 'Rosetta Terminal' - you do not need to use this again, for the foreseeable future in day-to-day activities.


---

### Reference Images

#### Setting Fonts in Terminal

<img width="750" alt="terminal_prefs_fonts" src="https://user-images.githubusercontent.com/10262117/196270459-12f5cfdf-cf2a-4af1-bafe-537848fdc64e.jpg">

<img width="750" alt="terminal_prefs_fonts" src="https://user-images.githubusercontent.com/10262117/196270703-872d90e1-abcb-448a-92d1-265a095914df.jpg">

<img width="750" alt="terminal_prefs_fonts" src="https://user-images.githubusercontent.com/10262117/196271247-07f2d836-6e32-452e-9a0a-99120654ce08.png">

<img width="750" alt="terminal_prefs_fonts" src="https://user-images.githubusercontent.com/10262117/196271898-722172fc-563c-4c34-9178-23732c8f15e3.jpg">

#### Settings Fonts in iTerm

<img width="750" alt="terminal_prefs_fonts" src="https://user-images.githubusercontent.com/10262117/196289899-a650c326-6fff-4605-b31a-dee85bff5857.jpg">

<img width="750" alt="terminal_prefs_fonts" src="https://user-images.githubusercontent.com/10262117/196289916-af70a963-beea-43a1-8c04-cdb7eb078b6f.jpg">

#### Creating Rosetta Terminal

<img width="750" alt="finder_applications" src="https://user-images.githubusercontent.com/10262117/196302410-8819e098-2c88-4a0b-ba4c-7369d217436f.png">

<img width="750" alt="finder_terminal_duplicate" src="https://user-images.githubusercontent.com/10262117/196302471-5d3a707f-265f-49e6-8dd0-a0c2c7fe8f7f.png">

<img width="750" alt="finder_terminal_rename" src="https://user-images.githubusercontent.com/10262117/196302524-e5c5d129-f2e3-4657-94f8-8cc586de0b7d.png">

<img width="750" alt="finder_terminal_getinfo" src="https://user-images.githubusercontent.com/10262117/196302579-f0a70508-b1d2-4fd0-8aa3-75744060d3e9.png">

<img width="750" alt="finder_terminal_openusingrosetta" src="https://user-images.githubusercontent.com/10262117/196302625-e09ae4ed-c736-48fa-8df0-8b6dbd8755ac.png">
