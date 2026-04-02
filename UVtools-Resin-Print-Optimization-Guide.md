This guide outlines the settings and workflow for optimizing resin 3D prints using UVtools, as shown in your video. This process focuses on adjusting "Bottom Layers," "Transition Layers," and specific "Wait Times" to improve bed adhesion and print quality.
UVtools Configuration Guide
1. Accessing Suggestions
Open your file in UVtools.
Click the Gear Icon (Settings) in the top-left corner of the "Suggestions" pane.
In the Suggestions settings window, you will navigate through the sidebar menu to configure specific print parameters.
2. Bottom Layers
Purpose: Ensures the model adheres firmly to the build plate.
Action: Toggle "Bottom layers" to ON.
Recommended Value: Usually 2 to 3 layers.
Logic: Keeping these to a minimum prevents excessive elephant’s foot while maintaining a strong foundation.
3. Transition Layers
Purpose: Gradually reduces exposure time from the bottom layers to the normal layers to prevent delamination or "raft peeling."
Action: Toggle "Transition layers" to ON.
Settings:
Transition type: Linear is standard.
Transition layers: Set between 8 and 10 for a smooth gradient.
4. Wait Time Before Cure (Rest Time)
Purpose: Allows the resin to stop moving and settle after the build plate reaches the cure position. This significantly reduces "blooming" and improves dimensional accuracy.
Settings:
Set type: Fixed Use a fixed time.
Wait time (Bottom): Set to 30.00s (for maximum adhesion on those first heavy layers).
Wait time (Normal): Set to 2.00s.
Transition: You can set the transition layers (e.g., 8) to gradually decrease this wait time from 30s down to 2s.
5. Wait Time After Cure
Purpose: Allows the newly cured layer to cool and harden slightly before the build plate pulls it away from the FEP film.
Settings:
Wait time (Bottom): Set to 4.00s.
Wait time (Normal): Set to 1.00s.
6. Layer Height & Model Position
Layer Height: Ensure your height (e.g., 0.050mm) matches your slicer settings. Avoid using "Layer height" suggestions unless you intend to re-slice the model, as changing this in UVtools can cause stepping issues.
Model Position: If the model is too close to the edge of the screen, use this setting to apply a safety margin (e.g., 50px) to avoid curing issues at the very edge of the LCD.
Finalizing Changes
After adjusting each section, click Apply.
A "Save suggestion changes?" prompt will appear; click Yes.
Once all settings are saved, click the Apply button in the main UVtools sidebar to update the file with these new parameters.
Pro Tip: Since you are using Anycubic Water Washable Grey, these longer "Wait Before Cure" times are excellent for preventing the "cloudiness" often seen in water-washable resins due to trapped resin movement.
