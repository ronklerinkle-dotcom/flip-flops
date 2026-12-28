PLATFORM FLIP FLOPS FOR GARRY'S MOD

OPTION 1: Wear them with PAC3 (no compiling)
1. Upload pac3/flipflop_l.obj and flipflop_r.obj somewhere that gives a direct download link.
2. In the PAC3 editor, add a model part, set its bone to the left foot, and paste the left link as the model.
3. Repeat for the right foot.
4. Adjust position and angles until they sit under your feet. Colour can be changed on the part.

OPTION 2: Compile into spawnable props
1. Install Crowbar (the Source modding tool).
2. In Crowbar's Compile tab, choose Garry's Mod and compile flipflop_l.qc and flipflop_r.qc from modelsrc.
3. Make a folder: garrysmod/addons/platform_flipflops
4. Copy the materials folder into it.
5. Copy the compiled files into addons/platform_flipflops/models/platform_flipflops/
6. Restart the game. Spawn with the console command:
   gm_spawn models/platform_flipflops/flipflop_l.mdl
