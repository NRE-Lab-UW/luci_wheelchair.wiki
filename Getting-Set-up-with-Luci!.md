# Setting Up Luci for Development
## Connecting Luci to a router
In order to send/recieve messages from Luci, both your local machine and Luci must be connected to the same wifi network. (eduroam will not work, as messages cannot be sent) Use a local router. The steps below detail this - they are copied here from the training PDF. 

1. Connect the batteries - the red plugs on the back of the wheelchair
2. When you first turn on the chair, and haven’t set things up through the setup tool, the chair will be in DEMO MODE. In DEMO MODE:
    - LUCI is not active by default. The top right yellow LED on the dashboard will be the only light that is on.
    - To engage LUCI, press the LUCI button and it will make a startup sound and the button will turn blue.
    - In DEMO MODE, the LUCI button toggles LUCI on and off.
    - Once the chair is setup in the setup tool, LUCI will not be in DEMO MODE anymore. In NORMAL MODE, LUCI will be active whenever the chair boots.
3. Setup the chair and an account using the setup tool
    - This step is will need to be done in order for your team to put the chair in normal mode, connect to wifi, get ip address info, share dev data with us.
        - Turn the chair on. (The first time you turn the chair on after hooking up the batteries, LUCI might make a bunch of beeping noises. You may need to turn it off and then back on again.)
        - Hold the LUCI button for about 10 seconds until you hear a jingle. LUCI starts a wifi hotspot for you to connect to to do the setup.
        - Select the LUCI network (called LuciSetup-###) on a device (computer or phone) and then open a browser
        - Ensure the small grey wheelchair key is close to the chair (it should already be clipped onto it)
        - Log into the network - Password: LuciSetup
        - You will have to go through the set up tool to create and account/connect to wifi
        - Rerun the setup tool and get the IP Address of the wheelchair - Save this
        - Restart the chair
        - Now that the chair is setup it will be running in NORMAL MODE. In this mode LUCI will be active whenever you turn the chair on. Pressing the LUCI button on this mode will activate OVERRIDE. When OVERRIDE is active, LUCI will deactivate for a short amount of time and then re-engage if it is pressed again, or if a certain amount of time has passed. The LUCI button will blink, and you will hear a pulsing sound to let you know that it is in override.

## Driving LUCI
Test drive - understand how the safety system works and it’s limitations.
1. Collision avoidance will work and is tested for all speed settings (profile 1, speed 1 up to profile 5, speed 5)
2. Step and Dropoff protection up to Profile 5, speed 3 is the max!
3. Small camera dead zone right in the front of the footplates due to the footplates
and people’s feet blocking the field of view.
4. There is a small deadzone right in front of the front caster wheels, so don’t put your toes there.
5. RECOMMENDED SPEED SETTINGS FOR DEV: Profile 5, Speed 3 or lower!

**Although LUCI will keep the chair from crashing into things, when testing new
code, controllers, or functionality, the best practice is to use lower speeds!**

## Visualizing LUCI in Foxglove
- Ensure you have the
 IP Address of the Wheelchair
- Download this [LUCI Foxglove Template](https://github.com/user-attachments/files/18645085/LUCI_FusionVis.json)
- Navigate to [Foxglove](https://foxglove.dev/)
- Connect to the wheelchair with its known IP Address 
- Import the Template!

### TODO: Explanation of Foxglove UI for Luci

The offical set up steps can be found here: 
[LUCI Training Docs](https://github.com/user-attachments/files/18644834/LUCI.Sandbox.SDK.-.Training.Docs.2.pdf)


## Running the Docker Container
> [!NOTE]  
> These steps are to be used on Linux (Ubuntu), but docker will NOT work on WSL2 on Windows

1. Clone this repository
2. `cd` into the root of this repo
3. Run `source ws-aliases.sh`
4. Run `ws-build` to build the image
5. Run `ws-start` to start the image
6. Run `ws-exec` to open an interactive shell into the container


To stop using the shell, run `exit` while inside the container, and `ws-stop` to completely stop and remove the container

Example:
```bash
mkdir -p ~/git/nre_luci_ura
cd ~/git/nre_luci_ura
git clone git@github.com:alyzenjeraj/nre_luci_ura.git . # Will need to set up SSH keys
source ws-aliases.sh
ws-build
ws-start
ws-exec
```