Do not use subagents. Do all planning, design, and coding in this main session only.  
Work in the current directory only. Do not read, write, or access anything outside the current directory.  
Do not search online, browse the web, or fetch external resources during your work.  
Output everything into a single, self-contained, runnable `index.html` file in the current directory (zero build step, zero placeholders, zero truncated code). Use Three.js via CDN import map for runtime in the browser, or pure WebGL if you want zero external dependencies.

Create an extraordinary, deeply polished, creative 3D animated scene of a pelican riding a bicycle along a coastal boardwalk at golden hour.

Core engineering constraints (these matter most):

1. Mechanically accurate bicycle:
   - Two equal-sized wheels with tires, rims, hubs, and radial spokes.
   - Connected diamond frame (top tube, down tube, seat tube, head tube, fork, chainstays, seatstays) with zero floating or disconnected tubes.
   - Crankset with chainring, crank arms, pedals that stay horizontal as they orbit, and a visible chain loop connecting the chainring to the rear cog.
   - Handlebars with curved stem and grips, leather-style saddle on a seat post, and optional small rear rack or woven basket with a bouncing fish.

2. Expressive, coherent pelican:
   - Built from thoughtfully sculpted geometry (lathe/extruded/curved shapes and layered feather tufts, not crude raw spheres and boxes).
   - Recognizable hooked upper bill, expressive eyes with catchlights, S-curved neck, short tail, and a translucent-looking gular pouch with subtle secondary jiggle as it rides.
   - Body properly seated on the saddle with subtle weight bob synced to the pedal stroke.
   - Both legs straddling the bike frame (one clearly on each side, zero clipping through tubes or wheels). Use exact 2D/3D analytical two-bone inverse kinematics (IK) so each webbed foot stays locked to its rotating pedal throughout the entire 360-degree revolution.
   - Wings reaching naturally to grip the handlebars (with subtle steering sway) plus secondary motion like a flowing red scarf or ruffled crest feathers trailing in the breeze.

3. Rich procedural world & atmosphere:
   - Endless or seamlessly looping coastal boardwalk/pier with wooden planks or paved path markings moving at exact ground speed matched to wheel rotation (omega = v / r).
   - Animated ocean surface with soft sun glints, warm sky gradient dome, drifting clouds, distant headland/lighthouse silhouette, railing posts, and occasional ambient details (tiny drifting sea spray particles, distant wheeling gulls).
   - Cohesive art direction: warm golden-hour key light with soft shadows, cool sky fill light, crisp rim light, atmospheric fog, tone mapping, and procedural canvas textures for wood, rubber, painted metal, and feathers so nothing looks flat plastic.

4. Camera, UI & polish:
   - Smooth OrbitControls plus a minimal, unobtrusive glass HUD allowing camera presets (Hero 3/4, Low Wheel, Portrait, Top-Down), Play/Pause, speed control, and lighting mood toggle (Morning, Golden Hour, Twilight).
   - Responsive resize handling, clean animation loop using delta time, and zero runtime console errors.

Be as creative and ambitious as possible with the visual storytelling, silhouette, lighting, and subtle life details (blinking eyes, pouch sway, steering micro-corrections, pedal cadence rhythm, scarf physics). Double-check every joint coordinate, frame attachment point, wheel ground contact (y = 0), and IK math carefully before writing the final file.

When you finish, report the following by checking your own session file and save to metrics.md
- Total token usage
- Input tokens
- Output tokens
- Total elapsed time
