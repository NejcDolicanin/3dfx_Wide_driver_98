Voodoo4/5 Wide Driver
Version 1.7

**************************************************************************************************************************************
Voodoo Series Driver Kit:			1.0
Voodoo Series Win9x 2D/3D Display Drivers:	4.13.01.0028
DirectX Driver:					4.12.01.0676
Glide 2.X Driver:				1.00.01.0107		(glide2->glide3 wrapper)
Glide 3.X Driver:				3.10.00.40410		(Glide sourceForge project)
OpenGL Driver Version:			3dfx OpenGL RE-ICD		(v1.0.0.0763)
**************************************************************************************************************************************

Release Notes
=======================================================================
Version 1.7
- Added a toggle, to disable hidding directDraw 8bit resolution hiding
Jedi knight/Misteries of the sith fetch 8bit resolutions then 16bit and has a limit on the table. Since Ive added so many, it would max out at 1280x720 for 16bit/hw. Hidden some 8bit resolutions from DirectDraw modetable. Hidden are 720x576, 768x480, 856x480, 960x720, 1152x864, 1280x720, 1280x800, 1680x1050, 1792x1344, 1856x1392, 1920x1200, 1920x1440, 1960x840, 2096x900, 2304x960, 2560x1080 
- Added Grand Theft Auto win 3dfx patch
- Glide performance optimizations UT 62fps->67fps
- New DirectX/Direct3d(3DFX32VS.DLL) based of 4.12.01.0675 sources, that were never complete.
  This was 3dfx update of existing driver with DirectX 8 update.
  Also added a bunch of performance optimizations.
- Added Software TnL toggle "Geometry assist" as 3dfx would call it. And some improvements to it. This toggles the driver reporting hardware TnL support 
  and instead of microsoft directX implementation it runs on the drivers. Still software ofc. Its a tiny bit faster (3d mark High geometry + max lights test).

Release Notes
=======================================================================
Version 1.6
- Removed 120hz refresh from 1960x840
- Removed the 120hz limit from 3DFX16VS.DRV, so now 144hz can be set if the monitor supports it.
- Fixed taskbar icons not visible (and other atifacts on desktop) when returning to the desktop from a game, and using higher than 2048x width resolution (ex 2560x1080) at 32bit, fix in 3dfx16vs.drv
- Fixed 3/4 image smearing in glide, when using higher than 2048x width resolution (ex 2560x1080) at 32bit
- Diablo 2 further widescreen patch fixes
- Diablo and Battlezone widescreen patch in WidescreenPatches
- New OpenGL RE-ICD, with all the fixes and upgrades I could find and solve.
- OpenGL s3tc/dxtn compressed textures now implement the required code in the ICD, not using dxtn.dll anymore. Leaving it in for MesaFx use.

Release Notes
=======================================================================
Version 1.5
- Game Ignition fix, that caused flickering of UI elements and eventually locked-up.
- Game Turok fix, reflections on the water were black.
- Added 640x480 and 800x600 equivalent resolutions for other aspect ratios
  - 768x480, 1144x480, 960x600, 1064x600, 1400x600

- Widescreen patches for games
  - Gta 2 (v10.3) 
  - Turok (Retail, not 3dfx rush version)
  - Ignition (3dfx patch ver2 and ver3)
  - MDK (retail + 3dfx patch + nocd)
  - Driver (Retail + 2.1 patch + 2.1 fix)
  - Diablo II retail + LOD expansion + patch v1.13d
  - Additional HOR+ patched .exe for Aliens vs Predator Gold

Release Notes
=======================================================================
Version 1.4
- Added 1960x840, 2096x900, 2304x960, 2560x1080 (21:9) resolutions.
- Replaced the display timing for 1920x1080 that now works fine with vga and dvi/hdmi.
- Fixed Alt-tab crashing in OpenGL games
- Trilinear texture filtering enabled (with a toggle). Still has to be set in-game.
- Renamed MesaFx texts in 3dfxTools to Opengl, to avoid confusion.
- MiniVdd driver minor fix that enables higher resolutions.
- One Glide fix, that fixes Ignition with 3dfx patch ver3 locking-up after language select.
- Fixed ScreenCapture not working, added DAC gama capture as was in koolsmokys version.
  F12 is now set as the Screen capture key by default.
- Previous SOF corrupted textures fix redone in a more propper way. No more texture corruption.

Release Notes
=======================================================================
Version 1.3
- New OpenGl driver MesaFx-7.4.4
	- Improvements that come with core mesa additions and a bit of a code cleanup
	- Sin fix when forcing 16bit textures, before the toggle was ignored for this games textures.
 
 Whats known to be broken:
	- Alt-tab
	- App tab residue after the game is closed
	- Trilinear single pass filtering is disabled on napalm, fallback to GL_LINEAR_MIPMAP_NEAREST

Release Notes
=======================================================================
Version 1.2
- Different Glide3 driver 3.10.00.40406 (based on sourceForge development version)
	- But now force 32bit in glide works correctly
	- Adjusted 2pxpc and analogSli, 1920x1080 and 1600x1200 can now run in 32bit without "sli pink lines".
- New OpenGl driver MesaFx-6.4.2
	- Adjusted for the new framebuffer/renderbuffer and texture format changes.
	- the only openGl ICD is now MesaFx in 3dfxogl.dll
	- Added Refresh Rate variable to 3dfx tools, that will set the highest-avaliable refresh rate for glide, DirectX and OpenGl games
	- Quake2 engine games removal of "GL_POINT_SMOOTH", increases fps by about 10%+
	- Implemented legacy extension GL_SGIS_multitexture, but just a wrapper to GL_ARB_multitexture, that superseded it.
- Changed some default driver settings, defaulted to 60hz refresh rate(lcd-s).
	- MesaFx force 16bit px and 16bit textures is now disable by default
	- Z-precision now defaults to Fast
	- d3d Guardband Clipping enabled by default
	- added Glide Guardband Clipping toggle, enabled by default
	- 3dfx splash disabled by default
	- Added agp command fifo
- Games that didnt work in the previous version, but now do:
	- Sin
	- Oni
	- Star Trek Voyager Elite Force
	- Heretic II (had random lock-ups)
	- Soldier of fortune
 
 Whats known to be broken:
	- Alt-tab
	- App tab residue after the game is closed
	- Trilinear single pass filtering is disabled on napalm, fallback to GL_LINEAR_MIPMAP_NEAREST


Version 1.1
- Fixed occasional lock-up on game start
- Added back sse2 texture downloads, that were removed from v1.0
- Fixed eventual crash from switching between windowed and fullscreen in glide
- Alt-tab wont crash openGl games anymore

Version 1.0
- Added extended resolutions (
	- 16:9 	- 1280x720, 1360x768, 1600x900, 1920x1080
	- 16:10	- 1280x800, 1440x900, 1680x1050, 1920x1200
	- 21:9	- 1680x720, 1792x768, 1920x800
- Increased max refresh rate from 120hz to 144hz for Glide and OpenGl games
- Added Glide resolution override
- Added 16bit force to mesaFx from 3dfxTools
- Fixed quake2 1280x960@60hz sometimes(always) resulting in black screen
- Some quality of life fixes from latest sourceforge glide source


What's in the distribution?
=======================================================================
This distribution contains Voodoo drivers and control panel for 
Windows 9x/ME. The DirectDraw portion of the drivers supports Direct3D 
when using DirectX 7.x, DirectX 8.x and DirectX 9.x.

Supported Hardware
=======================================================================
This driver set is for the VSA chip based Voodoo4/5. 


Installation
=======================================================================
* Extract the drivers, and double click ->"SETUP.EXE"<-


Extra notes
=======================================================================
- MesaFx 16bit overrides are enabled by default, disable it, for default MesaFx behaviour. 
Or 16bit will be used in all openGl games. This is important, should be used as a fps boost in older openGl games,
specialy Quake 2 engine ones. But for Quake3(for example), no need.

- If your using mostly VGA output, run the extra registry file for 1920x1080.
It will override the timing for this resolution and vga, with the ones provided by 3dfx.
\Extra\Win98\98_Set1080p_vga.reg

- Glide override resolution, was tested with Unreal engine games, it might work for others, or not ...
If it works, FOV has to be adjusted in-game. If default fov is 90 at 4:3, then its 106 for 16:9 and 121 for 21:9.
But fov is a personal prefference.

Game specifics:
- Quake 2: In some cases it will set higher gamma, that will also affect other openGl games. When outside the game,
go to 3dfx tools/gamma settings and move the gamma slider and apply. Move back to 1.3.
- Nfs5 - Green-ish smoke when burning rubber, force 32bit glide rendering in 3dfx tools.
- Unreal tournament - Glide running slower than other APIs. Glide has some extra settings enabled by default.
Open console "~", enter "preferences", it will open advanced settings. Under Glide disable Detail textures and Volumetric lights.

=======================================================================
ND 2025 - github link
3dfx Widescreen driver: https://github.com/NejcDolicanin/3dfx_Wide_driver_98
Glide - Koolsmoky fork: https://github.com/NejcDolicanin/3dfx_glide
MesaFx-7.4.4: https://github.com/NejcDolicanin/MesaFX-7.4.4