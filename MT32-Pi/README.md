# mt32-pi

`mt32-pi.cfg` is the settings file for the MiSTer Addons mt32-pi with the volume knob. Copy it to the mt32-pi's SD card and replace the file that is there.

What differs from the standard file:

- MiSTer control is on (`mister = on`).
- Sound goes to the board's audio chip (`output_device = i2s`).
- The 128x64 screen is set up (`type = ssd1306_i2c`, `height = 64`).
- The knob works (`scheme = simple_encoder`). If it turns the wrong way, change `encoder_reversed` to `off`.

Setup steps: https://docs.misteraddons.com/products/mt32-pi/
