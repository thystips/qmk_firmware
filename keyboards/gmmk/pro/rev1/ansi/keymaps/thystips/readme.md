# ThysTips's GMMK Pro layout

Fork from <https://github.com/qmk/qmk_firmware/tree/master/keyboards/gmmk/pro/rev1/ansi/keymaps/jonavin>

## Features

- Add Fn layer keys from Glorious Core mapping that's missing in the default qmk mapping
- Add PrtScr, Scroll Lock, Break, NumLock to Fn layer
- Implement Win key lock using Fn+Win like in Glorious Core firmware
- Fn+Caps Lock toggles the numpad layer; press the same shortcut again to switch back
- Layer 2 provides arrows on WASD and additional nav keys + right hand numpad with 00; an be used for Alt Code entry
- Layer 2 left spacebar Backspace
- Rotary encoder controls volume on every layer
- Double-tap Left Shift to activate Caps Word
- Fn+R repeats the last key; Fn+A performs its alternate action
- Fn+Y types the current WPM and prints it to the QMK console
    
- LED/RGB Functionality
    - RGB idle timeout (default 5 minutes)
        - Can be changed in FN layer with < and >
        - setting to zero disables timeout
        - indicators in FN layer using RGB in FN and number rows to show the timeout in minutes
    - LED address location map as enum definition in rgb_matrix_map.h
    - LED group lists for arrows, numpad, F row, num row, left and right side LEDs
    - initial default is a single colour; subsequent startups restore the selected RGB effect
    - Caps Lock lights its key in gold, Left Shift and both full side LED strips in cyan
    - Caps Word lights Left Shift and the full left side LED strip in white
    - Scroll Lock and Num Lock use the left side LEDs
    - Layer indicator on right side LED
    - Fn key and right side LEDs light up gold when Fn layer is active
    - Win Key lights up gold when Win Lock mode is enabled
    - Layer 2 activation lights up Numpad area
    - Fn + Z to turn off all RGB lights except rgb indicators; press again to toggle
    - Fn + Q restore RGB settings defualt settings

- Emoticons:
  - EMO_SHRUG    = `\_("/)_/`
  - EMO_CONFUSE  = (*_*)
  - EMO_SAD      = :'-(
  - EMO_NERVOUS  = (~_~;)
  - EMO_JOY      = (^o^)
  - EMO_TEARS    = (T_T)
  - EMO_TFLIP    = (ノಠ痊ಠ)ノ彡┻━┻

## rules.mk OPTIONS - Active features from userspace

STARTUP_NUMLOCK_ON = yes
    - turns on NUMLOCK by default

IDLE_TIMEOUT_ENABLE = yes
    - Enables Timer functionality; for RGB idle timeouts that can be changed dynamically

INVERT_NUMLOCK_INDICATOR
    - Inverts the Num lock indicator, LED is on when num lokc is off

RGB_MATRIX_FUNCTION_COLOR
    - Choose color use when pressing FN. See list: <https://docs.qmk.fm/#/feature_rgb_matrix?id=colors> 
    
## All layers diagram

Default layer:

![kb-base](https://i.imgur.com/As4xB5R.png)

Fn Layer: 

![kb-fn](https://i.imgur.com/6fhy2TT.png)

Layer 2 (Caps Lock Mod):

![kb-caps](https://i.imgur.com/NVZXAvU.png)
