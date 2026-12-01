> [!IMPORTANT]
> ### This project is no longer updated. You can find my newest tools—including **AVR_CalX**, **REW2Ai**, and **REW_Renamer**—**[at this link on the AVS Forum](https://www.avsforum.com/threads/software-rew-avr-calibration-tools-avr_calx-rew_renamer-rew2ai-avr_bms.3358165/)
**, which focuses on audio calibration for any AVR with the help of Ai.

The original Acoustica project by OCA was meant for receivers that are compatible with the MultEQ app.

Acoustica w/ adjustable "Enhanced Dialog Clarity" filters.
  
Note: This beta fork is intended to behave the same as the main branch of Acoustica created by ObsessiveCompulsiveAudiophile (OCA).  However, when the "Enhanced Dialog Clarity" box is checked, it gives the user access to the EDC filter values.

*Warning: A user that decides to optionally change the EDC values in this fork, needs to have the skillset to ID the issue they are resolving and understand what these settings do to the C channel.  This is NOT meant for random values to be entered.  Experiment at your own risk. 

The settings you use in the EDC filter will be reflected in REW's graphs for Cfinal and Cfilter.

** Yes, I requested and was given permission to edit / modify the script by OCA. OCA has moved onto a newer version called Acoustix, which can be found on his YouTube channel.
https://www.youtube.com/@ocaudiophile 

This is an optional setting for advanced users.

*** For those who don't like to see options, simply don't click on the "advanced settings" button in Acoustica.

Audyssey-based Sound Optimization Tool for Denon/Marantz AVRs.

Harnessing the power of [REW](https://www.roomeqwizard.com/) and proprietary algorithms, A1 Evo aims to produce world-class room correction for MultEQ, MultEQ XT, and XT32 AVRs. Improvements remain worthwhile for basic MultEQ, but improve further with more capable XT & XT32 hardware.

AVRs must be compatible with MultEQ Mobile app (~2016 onward), though the app itself is not required.

### Key Resources
* [YouTube Guide](https://www.youtube.com/watch?v=wQHF0-MOMMY)
* [Downloads](https://drive.google.com/drive/folders/1O-KcP9jfBYZePW9lGPE2sbqrx_x96Vrr)
* [Discussion thread](https://www.avsforum.com/threads/acoustica-latest-and-greatest-from-oca-for-denon-marantz-only.3324025/)
* [Quick Guide Windows](./docs/quick-guide-windows.md)
* [Quick Guide Mac](./docs/quick-guide-mac.md)

### Local Build & Development

#### Prerequisites

- [Git](https://git-scm.com/downloads) - Version control system
- [Node.js](https://nodejs.org/) - JavaScript runtime (v18 or later recommended)
- [npm](https://www.npmjs.com/) - Package manager (included with Node.js)

##### Linux Installation Example (Debian/Ubuntu)

```bash
# Update package lists
sudo apt update

# Install Git
sudo apt install git

# Install Node.js and npm using NodeSource repository
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installations
git --version
node --version
npm --version
```

#### Clone the Repository

```bash
git clone https://github.com/ObsessiveCompulsiveAudiophile/A1EvoAcoustica.git
cd A1EvoAcoustica
```

#### Install Dependencies

```bash
npm ci
```

#### Start the Program

```bash
npm start
```

This will launch the A1 Evo Acoustica tool.

#### Build Executables

```bash
npm run build
```

Or for a specific platform ([available options](./package.json))

```bash
npm run build-windows
```

[LICENSE](./LICENSE)
