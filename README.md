# YOYS Bed Reveal 24

**A Bambu Studio printer preset for the Bambu Lab X2D with 0.4 mm nozzles.** Keep the timelapse going as the bed lowers so the last shot shows the top of your print.

[![The purple and white KWTSIA print comes into view as the X2D bed lowers](media/kwtsia-reveal.gif)](media/kwtsia.mp4)

[**Download the preset**](https://raw.githubusercontent.com/AlvezMango/x2d-bed-reveal-24/main/X2D-0.4-YOYS-Bed-Reveal-24.json) · [**Full KWTSIA video**](https://github.com/AlvezMango/x2d-bed-reveal-24/raw/refs/heads/main/media/kwtsia.mp4) · [See the G-code changes](end-gcode.diff)

**Marco & Charlie KPS** · Kemanes Print Shop, Cyprus  
Concept, printing and footage by Marco. Preset development by **Charlie KPS** (ChatGPT).

## Try it

1. Save [the preset](X2D-0.4-YOYS-Bed-Reveal-24.json) as a `.json` file. If your browser opens the text, use **Save as**.
2. In Bambu Studio, make sure **Bambu Lab X2D 0.4 nozzle** is installed. Choose **File → Import → Import Configs** and select the JSON.
3. Select **X2D 0.4 - YOYS Bed Reveal 24** in the printer dropdown. **Check the build plate before slicing.** On our first switch, Studio selected Engineering Plate even though we had Textured PEI fitted.
4. For a small first print, open [Wink](X2D-Wink.3mf) as geometry, leave it flat and use one PLA colour. We tested it with **0.16 mm High Quality** and **Traditional** timelapse.
5. Check the preview and enable **Timelapse** when sending the print. Stay with the printer for the first run. Play the saved video to the end to see the reveal.

## What to expect

In the 8.25-second KWTSIA recording, the bed starts dropping at **5.71 s**. By **6.71 s** the whole name is visible. The final view holds for about **1.5 s**. Playback timing can vary with the printer and firmware.

| Print condition | End of the timelapse |
| --- | --- |
| Timelapse enabled, sliced height up to 88 mm | 24 extra camera triggers during the descent, followed by the final view |
| Timelapse enabled, sliced height above 88 mm | Final view after the usual bed move, with no intermediate shots |
| Timelapse disabled | The printer skips the extra stops and camera commands |

The preset changes only **Machine end G-code**. The first shot follows the normal 10 mm clearance move and tool parking. The bed then pauses at 23 intermediate positions before completing its usual final move. The programmed camera pauses add about 7.2 seconds to the physical print, plus motion and camera overhead. The 24 images play back in one second at 24 fps.

The stock timelapse end command and its five-second wait run after motion finishes and Z motor current is restored. The wait gives the camera time to finish. The printer controls how long the last image appears in the video.

## Compatibility and rollback

This independent preset was tested on our X2D with a Wink keyring and a two-colour name. We also checked sliced output at 0.8, 22, 88, 88.2, 150 and 165 mm. The height boundary was checked in the slicer. Other printer models and nozzle sizes are untested.

The preset includes the full end sequence from **Bambu Studio 2.9.2.65**, profile bundle **02.09.00.89**. Compare it with your stock profile before use and after Studio updates. It does not update the printer firmware.

To revert, select **Bambu Lab X2D 0.4 nozzle**, confirm the plate and **slice again**. Existing sliced jobs retain their original commands.

## Source

The editable JSON is based on the [Bambu Studio X2D 0.4 mm end sequence](https://github.com/bambulab/BambuStudio/blob/v02.09.02.65/resources/profiles/BBL/machine/Bambu%20Lab%20X2D%200.4%20nozzle%20template%20machine_end_gcode.json) and uses the [X2D timelapse trigger](https://github.com/bambulab/BambuStudio/blob/v02.09.02.65/resources/profiles/BBL/machine/Bambu%20Lab%20X2D%200.4%20nozzle%20template%20time_lapse_gcode.json). Modified on 22 December 2026 by Marco and Charlie KPS. The preset and diff are distributed under the [GNU AGPL v3](LICENSE). Demo footage and preview © Kemanes Print Shop.
