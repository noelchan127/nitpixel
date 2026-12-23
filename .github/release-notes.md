## Nitpixel 1.4.0

Changes since 1.3.0.

### Easier to understand
- **Sample pictures under every test** show a good result and the common problems, each with its fix. They're exaggerated so you can tell them apart even on a badly set up screen
- **Far fewer words:** each test now asks one question, such as "Can you see the dark patches?". Extra tips are behind **More help**
- **Help in fullscreen:** press **H** (or the Help button) to see the same pictures over the pattern while you use the monitor's menu
- **Picture buttons** for choosing a test, and a shorter setup checklist with a link to it at the top
- **Plainer names:** White clipping is now White level, and Uniformity & burn-in is Dead pixels & burn-in. Old links still work
- **Edges & overscan** explains pixel shift, which can hide an edge line on an OLED and is normal
- The light/dark mode button is now a sun or moon symbol
- The line under the preview warns you if Windows HDR is on or the page is zoomed in by pinching
- The Fullscreen button stays directly under the preview, and keyboard hints are hidden on touchscreens

### Fixes
- **Motion clarity:** browsers that round their clock to whole milliseconds could show the wrong refresh rate (250 Hz on a 240 Hz monitor, 58.8 Hz on a 60 Hz one) and move the objects at slightly the wrong speed
- **Motion clarity:** moving the window to a monitor with a lower refresh rate no longer counts as up to 180 dropped frames, and objects no longer start at the wrong speed each time the test opens
- Pressing F twice quickly could leave the browser stuck on a blank fullscreen
- Holding F down no longer flips fullscreen on and off
- The screen size shown is right at fractional display scaling (a 2560-pixel-wide screen at 150% was shown as 2561)
- **Dropped frames:** single missed frames are now counted at 360 Hz and above in browsers with a whole-millisecond clock, and Frame skipping no longer starts with Motion clarity's count
- Changing refresh rate or monitor is noticed sooner
- **Windows High Contrast:** Text & sharpness keeps its light and dark halves, and fullscreen keeps its colours
- Keyboard: Tab goes through the fullscreen buttons in order, and a selected button no longer fades away
- **Better advice:** black level, white balance, tinted greys, OLED text fringes and colour temperature on TVs, plus tips for Safari, iPhone cameras and Macs
- Very narrow phones: the light/dark button stays beside the title
- **Text & sharpness:** the sample text sits on a solid background, so browsers can smooth it the way they smooth normal text (ClearType)
- **Frame skipping:** the notes said a missed browser frame makes two boxes brighter; it's one

### Behind the scenes
- The browser test now also checks refresh-rate measurement from 60 to 600 Hz (including with uneven, rounded clocks), the sample pictures, the fullscreen help on every device shape and the F key
