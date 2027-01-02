```
.   *      .         .      *       
                     .      .     *     .       .     .      .    
                .         .       .         .     .       .     
            .      .      .    .      .      .         .     .  
       .         .     .        .         .      .      .       
   .      .      .      .     .      .      .     .      .    . 
.         .     .      .      .     .      .      .     .       
      .      .      .     .      .      .      .     .      .    
   .     .      .      .      .      .      .      .     .     
.      .      .     .      .      .      .      .     .      . 
      .      .      .      .      .      .      .      .      .   
   .      .      .     .      .      .      .      .     .     
      .      .      .      .      .      .      .      .        
         .      .      .      .      .      .      .           
            .      .      .      .      .      .              
               .      .      .      .      .                 
                  .      .      .      .                     
                     .      .      .                        
                        .      .                           
                           .    .                            
                              .
                    ████████████████
                 ██████████████████████
               ██████████████████████████
             ██████████████████████████████
           ██████████████████████████████████
          ████████████████████████████████████
         ██████████████████████████████████████
        ████████████████████████████████████████
       ██████████████████████████████████████████
       ██████████████████████████████████████████
    ███╗ ██╗ █████╗ ██╗  ██╗ ██████╗ ██╗ ██╗████████╗
    ████╗██║██╔══██╗██║  ██║██╔════╝ ██║ ██║╚══██╔══╝
    ██╔████║███████║██║  ██║██║  ███╗███████║  ██║   
    ██║╚███║██╔══██║██║  ██║██║   ██║██╔══██║  ██║   
    ██║ ╚██║██║  ██║╚██████╔╝╚██████╔╝██║ ██║  ██║   
    ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝  ╚═════╝ ╚═╝ ╚═╝  ╚═╝   
       ██████████████████████████████████████████
       ██████████████████████████████████████████
       ██████████████████████████████████████████
        ████████████████████████████████████████
         ██████████████████████████████████████
          ████████████████████████████████████
           ██████████████████████████████████
             ██████████████████████████████
               ██████████████████████████
                 ██████████████████████
                    ████████████████                           
                           .    .                            
                        .      .                           
                     .      .      .                        
                  .      .      .      .                     
               .      .      .      .      .              
            .      .      .      .      .      .           
         .      .      .      .      .      .      .        
      .     .      .      .      .      .     .      .     
   .      .      .     .      .      .     .      .      .  

.     .      .      .      .      .      .      .      .   
      .      .      .     .      .      .      .     .     
         .      .      .      .      .      .      .        
            .      .      .      .      .      .           
               .      .      .      .      .               
                  .      .      .      .                  
                     .      .      .                      
                        .      .                        
                           .                            
                              .                             
                                 .
```

---

# CURRENT RELEASE — Naught Audio Player (v3.10.KY + 128-tap hidden SRC)

**Product name:** Naught Audio Player (formerly VOID Player / VoidPlayer_Clean)  
**Website:** https://naughtaudio.com  
**Engine code identifiers** (VoidKernel, etc.) are unchanged for stability; **user-facing branding** is Naught Audio.

Newest documentation first. Older release notes and historical lore follow below (newest → oldest). **Stop at the Historical documentation archive banner if you want what the binary actually does.**

**Tag:** `v3.10.KY` (lead gains are integer IEEE binary32, then one Q30 convert; open, engage, and wet ramps, the seat and tape exp, one-pole design, the width and reverb ticks, makeup, and the dither add are fixed point; the JUCE store stays the handoff; from 88.2 kHz up the room is still the FDN) + **Naught Audio rebrand**  
**Product:** **Naught Audio Player** (formerly VOID Player / VoidPlayer_Clean; JUCE 7, Windows primary)  
**Website:** https://naughtaudio.com  
**License:** Free personal use = **`EULA.md`**; commercial = **`LICENSE_COMMERCIAL.md`** / considerthecoin@protonmail.com  
**Copyright:** Timothy Hart Branton JR / Naught Audio  
**Binary:** `NaughtAudioPlayer.exe` (title bar: **Naught Audio Player v3.10.KY  ·  Created by Timothy Hart Branton JR**)  
**UI skins:** **Naught Skin** combo — *Luxury Lime* (default, lime) / *CosmoNaught Cyan* (this session only) / *Control Room Amber* (the engineer’s seat, luxury plates, hot amber, and it stays on the next launch) / *Concert Hall Yellow* (a house seat facing a horn array, luxury plates, signal yellow, and it stays on the next launch) / *No Background* (blank black, and it stays on the next launch). Look only.  
**Dry Mode:** one-toggle plain recording path (right column). **Master Wet** is the level while Dry is off. **Master Dry** is the level while Dry is on. The toggle does not move either slider. Touching a stacked control exits Dry, restores the snapshot, and keeps the control you just moved. See Controls guide.  
**Hidden SRC:** no filter UI. Native match (file ≈ device) = no SRC. Exact 2:1 (e.g. 96k→48k) = 31-tap halfband, multiplied in Q30, with float only at the buffer edge. Any other ratio = hidden **128-tap Kaiser β=11** polyphase (256-phase tables, sample multiply in Q30, float at the buffer edge) instead of JUCE resample. Offline proof: `tests/void_polyphase_src_test.exe` (ALL PASS). Kernel stays **32** RT taps; that is early IR, not SRC.  
**Playlist / hover:** long names **ellipsis** at 14 pt; hover shows the full title. Hold a row and drag it to change the order. A short click still plays. Right-click a row for Play, Remove, or Show in Explorer. That right-click does not start the row. While a file is playing, the billboard shows **Title - Artist** when those tags exist, otherwise the filename. Billboard **keeps Unicode** letters (CJK, accents); em-dash / curly quotes still map to ASCII. Hover any control for a short plain-language tip.  
**HU hang harden:** clicking the next track **keeps** the live Exclusive client (no WASAPI teardown mid-album). Concert DSP, natural pro-xfade, knobs, and Exclusive-as-default are unchanged. Mixed-rate click uses the existing native / halfband / polyphase attach. Native Exclusive match still happens on **Play** and the **Exclusive** checkbox.  
**HV click join:** mute stays through attach/start (no mid-load unmute pop). Live click does **not** open the wrapped first file (that hung on the last playlist row). FDN/kernel clear on the muted callback; previous-tail hold-join kept; ~5 ms raised-cosine unmute. Natural album xfade is still the full pro path.  
**HW last-row / pop:** HV still froze the last playlist row (timer + `changeListener` wrap-xfade to track 0 on stale pos/len) and still popped (mute dumped zeros; FDN slam on a short click mute; hold-join never ran on the manual path). HW **suppresses wrap xfade for ~3 s** after a click, requires the playhead to actually be in this file, holds the last sample through mute, cosine-joins after DSP, and does **not** clear FDN/kernel on a click mute. Natural album wrap/xfade still runs after that window.  
**HX click deadlock / double pop:** HW still Not-Responding on a fast last-row click: the Exclusive callback called `isPlaying`/`getCurrentPosition` **before** mute, so it held the transport lock while the UI `stop`/`setSource` waited. Mute/hold now runs at the **top** of the callback (no transport lock). Click mute is a **latch** (cannot expire mid-load). Rapid clicks coalesce to the **latest** row. After load there is **one** hold-join — no remute (that was the double pop).  
**HY rapid-click freeze:** HX popping was gone, but any fast playlist click still Not-Responding. Live click was waiting on VoidBuffering’s **0.75 s / 8000-spin prefill** on the UI thread (slow clicks waited it out). Live click now does a **light prefill** (1–2 chunks, ≤48 spins); the rest of the cushion fills on the readahead thread. Play / cold load still use the full prefill.  
**HZ last-row Not Responding:** HY still froze on the last playlist row. Live Exclusive click now **opens the file on a worker thread** and **destroys the old buffer off the UI thread**. Wrap xfade to track 0 cannot arm until the playhead has actually started this file.  
**IA last-row freeze:** the album-xfade timer was **prepping the last file on the UI thread** (full 0.75 s prefill). Clicking last then opened that same file again. IA **steals** a prepped next transport and Exclusive xfade prep uses **light prefill**.  
**IB last-row play/paint:** IA stole the next transport, then **stopped, detached, and `prepareToPlay`'d on the UI thread before `start()`**, with unmute 80 ms later. The selected-row paint never finished and the last track did not play (Exclusive stayed muted through the hang). IB **starts, paints, then unmutes immediately**; steal does not `prepareToPlay` or wipe the ring; live click skips UI-thread prefill (TimeSlice fills).  
**IC last-row Not Responding after play:** IB painted and played, then still froze. `next.setSource(nullptr)` was **releaseResources** of the stolen last-file buffer on the UI thread (waits on TimeSlice decode). Wrap `createReaderFor` of track 0 was still on the message thread. IC **pins** the stolen buffer, does not wipe a ring already at 0, and opens the wrap file **off the UI thread**.  
**ID last-row Not Responding after play:** IC still froze after paint+play. Readahead is **Priority::highest on the UI cores** and was spinning (`useTimeSlice` return 0) to fill a **5 s** last-file buffer, so the message pump starved while Exclusive kept playing. ID **yields** that fill for 4 s after a live click (1 chunk / 15 ms). Live `setSource` and wrap next-attach run **off the UI thread**.  
**IE last-row paint regression:** ID deferred `selectRow` until after worker `setSource`, so a last-row hang left the yellow current-row on the **previous** track. IE paints the clicked row **on the click**; live `setSource` is back on the UI thread (40 ms drain); readahead drops from **highest → normal** for 4 s so Exclusive fill cannot starve the message pump.  
**IF last-row play + empty clocks:** IE painted the last row and it played, then still Not-Responding — live `setSource` was back on the UI thread waiting TimeSlice `releaseResources` of the previous file. IF keeps **paint-on-click**, moves live `setSource` **off the UI thread**, wrap next-attach **try_lock**s the swap mutex, and starts readahead at **Priority::high** (JUCE `highest` is Win32 **TIME_CRITICAL** on the UI cores). Empty-player **`0:00 / 0:00`** paints on the first frame; Exclusive WASAPI open waits until after that (the ~1–2 s clock delay at launch).  
**IG last-row TimeSlice spin:** IF still froze after paint+play. Album-xfade wrap starts filling the **last** file from an empty ring; `useTimeSlice` returned **0** (busy-spin, no wait) on the UI cores, so the message pump starved while Exclusive kept playing. IG **does not decode** during the 4 s click yield, and a hungry fill waits **5 ms** instead of spinning.  
**IH click start + 96k last-row:** IG’s 0-chunk yield plus underrun **advancing the playhead** made manual clicks start **into** the file (large 24-bit 96k FLAC). IH **rewinds to sample 0** and nose-fills **2 chunks on the worker** before start; underrun **holds** the playhead; wrap’s first FLAC decode runs on the **wrap worker** (not TimeSlice/UI cores); readahead is **normal / below-normal** during a click; one 32k chunk per slice.  
**II last-row clock freeze (all types):** IH still Not-Responding on the last row after paint+play — **seconds counter stuck** because the message pump was dead. `juce::Thread::setAffinityMask` after `startThread` never pins the live TimeSlice, so last-file fill shared the UI cores (0,1,6,7) while Exclusive held 2–5. II **pins fill to leftover high cores** (8-core: 6–7 / `0xC0`) via **live `SetThreadAffinityMask`**, **pins the message thread to leftover low cores** (0–1 / `0x03`), parks the decoder pump on fill cores, and reads the clock atomic instead of `getCurrentPosition`. Shared uses leftover cores outside the Auto audio mask. Click still starts at sample 0; empty-player `0:00 / 0:00` still paints on the first frame.  
**IJ last-row 30 s preload:** II still froze. A leftover gapless thread (started in `prepareToPlay`) **re-decodes ~30 s of the next playlist file in a loop**. On the second-to-last row that file **is the last track**, so click-last triple-decoded it. Natural xfade **commit** also ran `stop` / `setSource` / full prefill / `createReaderFor` on the message thread. Ship pro-xfade **does not start** that thread; commit is **off the UI** with light prefill.  
**IK last-row TimeSlice spin:** IJ still spun into Not-Responding. JUCE TimeSliceThread **busy-spins** when a second client is queued (`timeToWait=0` if `index!=0`). Wrap-filling the last file was that second client. IK **parks wrap-next** (no TimeSlice client until the live transport needs fill / xfade begins) and TimeSlice **always waits ≥5 ms**.  
**IL last→0 wrap double pop:** IK last-row freeze is gone and natural wrap last→0 plays, but the join **popped twice**. Blend-complete slammed full wet onto dry T2, then commit **tore both transports**, rebuilt a new ring, **seek-wiped** the mid-file playhead, and **200 ms muted + unmuted from zero ×4** (same class as HX remute-4). IL **steals** wrap-next onto main (pin prepared + playhead so `setSource` seek-0 is a no-op), **one** hold-join, **one** wet open. No rebuild, no remute.  
**IM title credit + rack type:** native title bar is **Naught Audio Player  ·  Created by Timothy Hart Branton JR** (`ProjectInfo::projectName` stays `NaughtAudioPlayer` so settings paths do not move). All function labels are **16 pt bold** (was mixed 15 / 16 / 18). Wordmark, billboard, and clocks stay larger.  
**IN rack labels actually 16 pt bold:** IM set 16 pt, but JUCE **shrinks** a Label to fit its box (default 70%). Exclusive / Soft Clip Dry / Purity Mode had long parentheticals in a **200 px** box (~387 px at 16 pt), so Exclusive clipped at **low la...** and those names looked thinner. Naught Limiter sat in **100 px**. IN **does not shrink**, drops the parentheticals (full wording stays on hover), and widens Multi-Band Tape / Limiter boxes.  
**IO right-column strip:** IN shifted Dry Mode / Limiter / knobs **70 px left** (and Dry another 20 px), so they sat on slider values and Soft Clip / Multi-Band labels. IO puts that strip back on the **right edge**, aligns Dry with the limiter X, and stops slider value boxes before the strip.  
**IP pinch:** IO clipped **Naught Limiter** to **Naught Limi...**. Strip moves **55 px left** of IO (still **15 px right** of the IN clash). Slider / combo tracks and dB boxes stop before Dry / knobs.  
**IQ knob readouts:** Threshold / Ceiling / Release **numbers** sit centred under those captions (they were left-justified in the same box).  
**IR Wet Output label:** rack text is **Wet Output (dB)** so `(dB)` fits the 180 px 16 pt box. Full name **Wet Output Gain** stays on hover. Slider column unchanged.  
**IS Wave 1:** a file that will not open does not say “ready”, and a bad click puts the yellow row back on the song that is still playing. Mix sliders show one readout. Limiter knobs match the live floors (−3…0 threshold, −1.0…−0.3 ceiling). Save while Dry writes the restored stack. In this pass the 7-band panel was still a stored editor; **IV** makes those lanes live. Concert mix, Exclusive, and Q30 are unchanged.  
**IT Wave 2:** while Dry is on, a stacked toggle (Tape, Kernel, Bypass, Console, Horn, Limiter, Soft Clip) or a Saturation pick exits Dry, restores the snapshot, then keeps that new position. Sliders and Upsample already did. Concert mix, Exclusive, and Q30 are unchanged.  
**IU Wave 3:** dragging the seek bar while Exclusive or playback is live reads the length from the clock and applies the jump on a worker. The window does not take the transport lock. Concert mix and Q30 are unchanged.  
**IV Wave 4:** the 7-band panel is live. Sub through Air are split, then each lane's drive, compression, and roll-off run in Q30 after the existing Warmth glue. Enabled off bypasses that lane and keeps its sound. Concert lane drives stay about 1.10–1.20, the light end of that curve. Mix, limiter floors, and Exclusive are unchanged.  
**IX Wave 5:** Dry/Wet, Reverb Gain, and Wet Output scale the live kernel wet and the Gardner hall tail while Naught Kernel is on. Concert positions (155% / +1.6 dB / +2.2 dB) are scale 1, so the current hall stays. Pull any of the three toward the left and the room gets smaller; put it back and the hall returns. Warmth, the 7-band split, limiter floors, and Exclusive stay. This pass left the kernel wet cap at 0.12; **IY** raises that ceiling to 0.42.  
**IY Wave 6:** Stop during a crossfade clears the blend so the next Play starts clean. A custom preset publishes the 7-band lanes, so the sound matches the file without moving a knob. Purity Mode's checkbox and the priority flag stay together. The Exclusive box matches the device that actually opened. The early-kernel ceiling is 0.42, so Concert's requested 0.14 arrives (it was clamped at 0.12) and the three room sliders can make that early room louder than Concert, up to about 0.41. Warmth, the 7-band curve, limiter floors, and Gardner's 0.18 mix constant stay.  
**IZ exact sliders:** Click a mix slider, warmth, crossfade length, a limiter knob, or a tape-lane slider, then the arrow keys move **one real step**. Dry/Wet is 0.01 (1% on the readout). Reverb Gain and Wet Output are 0.1 dB. Warmth is 0.1. Crossfade length is 0.1 s. Limiter threshold and ceiling are 0.1 dB. Release is 10 ms. Tape lanes are 0.1, or 100 Hz on cutoff. The mouse drag is the same step, one pixel at a time, from the current value. The seek bar still jumps to where you click. Arrow keys change playlist rows only while the playlist itself has focus.  
**JA pole honesty:** Lightning (3400 Hz), lead body / presence / air (280 / 2800 / 7500 Hz), and metallic tame (6000 Hz) use a true one-pole `exp(−2πf/sr)`. The old linear coefficient was clamped, so those filters sat near 1.7–2.7 kHz. Mix amounts stay: lightning boost 0.023, metallic cut 0.13, lead-air gain 0.006. The output is TPDF-dithered to the device word (24-bit when the device reports float or 32). A monitor line under Pro Crossfade, centered between the skin combo and Delete, shows peak hold, short-term LUFS, and correlation. The billboard above the masters is two lines. It does not change the samples except for that last dither. High and Air tape lanes stay off. Void-zero stays a 0.028 sub blend. Kernel 0.14 and Gardner 0.18 stay.

**JB playlist keys and quiet edges:** Up and Down only move the highlight. Enter and Space play that row, and the same key again stops it. Left and Right change song only while the playlist has focus, so a slider keeps its arrow keys. A burst of those keys keeps one load and the latest request. Switching folders, and Play from the start, output hard silence instead of a frozen tail sample. A live song change still holds one sample for the join. Metallic tame stays 0.13. The JA poles and the monitor line stay. The startup title is two lines. Pro Crossfade and that meter share a center between the skin combo and Delete, with a matching gap above and below the slider.  
**JC CPU Affinity Off:** The CPU Affinity combo adds **Off** (id 6), after Intel P-cores. **Auto** (id 1) stays the ship default. Off unpins only the audio callback: that thread may run on any process core, and its ideal processor is cleared. Exclusive no longer forces that thread onto cores 2–5. The decoder and the window stay split. On an 8-core Exclusive machine that is still decoder cores 6–7 and window cores 0–1. In Shared mode, Off splits those threads around the Auto mask. Pro Audio / MMCSS stay. Loading Naught Signature Sound or Concert puts the combo back on Auto. Off is stored inside a saved preset (`cpuAffinity`). It is not a separate boot setting, and Dry does not lock it. Metallic tame stays 0.13. The JA poles, the JB keys, and Concert DSP stay. Concert boot log `v3.10.JC`.  
**JD uniform window scale:** The window opens at the largest 1152:900 picture that fits the monitor, caption included. Resize and maximize keep that aspect, including on a short screen. The controls stay in the same places on that picture. A size change does not run the layout again and does not resample the room on every step. One present follows when the size settles. Concert DSP and CPU Affinity are unchanged. Concert boot log `v3.10.JD`.  
**JE plates and two masters:** No Background is a blank black field. Lime frames stay. It is the one skin that stays selected on the next launch. Luxury Warm is still the default, and CosmoNaught Cyan is still this session only. Drop audio onto the window to append it to the playlist. Playback keeps going, and the playing row stays put. A file the player cannot open is a status line. An empty list selects the first row and does not start it. Play starts that row. Click a stage name to open its plate. Click that name on the plate, or Close, to put it away. The checkbox only turns the stage on or off. Horn has Air and Bite. Console has Presence and Drive. Kernel has Early mix plus Dry/Wet, Reverb Gain, and Wet Output. Limiter Threshold, Ceiling, and Release are sliders on their plate. Soft Clip has Warmth Drive and Tape or Tube. Every Concert detent is the same number as JD. Master Wet and Master Dry are separate. Transport gain stays 1 except a hard mute. One listening gain is applied once, after the stack and before the last-good capture. Load Audio, Load Folder, and Load IR are a near-solid black glass. The rack wordmark sits behind Load Folder, so those three stay darker than the playlist. Play and Stop are a slightly clear green and red. Prev and Next stay solid black. Every UI letter has a one-pixel black halo so the lime stays readable on the room. Prev and Next under the playlist take the same step as Left and Right. The space under CPU Affinity is the waveform of the loaded file, on the same glass as the playlist. Click it to seek. The level meter is a vertical pair under Naught Limiter, on that same glass, down the right side. The file picture is built off the audio thread. Concert boot log `v3.10.JE`.
**KY integer leftovers:** Lead's five gain lines stay the float32 formula. They are integer IEEE binary32 multiply and add, then one conversion to Q30. A rounded Q30 multiply of those constants missed the existing gate of 4 counts, and the constructor grid stayed inside that gate. The open, engage, and wet ramps are sinHalfPiQ30 and raisedCosQ30. Endpoints are exact, and the constructor stayed within 2 float32 ulps. The seat smoother and the tape attack and release are one exp per block, then Q30, within 2 counts. One-pole coefficients use expNegToQ30 when the rate changes. The 48 kHz air pole stays 976128409. Kaiser live rows are q96FillPhase. kernel() stays double for the compare, and the constructor spot stayed within 1 LSB. The width LFO phase, the halo phase, and the breath phase are uint32 table indexes. The reverb audio tick is dbTickQ48. Settled 3.2 dB stayed within 128 Q30 counts of decibelsToGain. Makeup 1.05 and 1.08 are the stored constants. Dither is an integer add on the Q30 pre-buffer after the meter, then one float rewrite. The difference against the float add stayed within half a Q30 count. Float remains at the JUCE transport entrance and the final Q30-to-float store. Unity dry still returns before that store. Gardner's FFT stays float when that tail is the live room. The FDN base and the FDN damp coefficient are one float expression, then one quantize. Warmth drive stays integer IEEE binary32 because 0 through 20 does not fit Q30. The 5 Hz DC alpha is the integer IEEE form of the linear one-pole, cached when the rate changes. The neural modulator sine is control, quantized once per cadence. Meters stay display math. IR ingest and the loadTrack first-block cosine stay on the message thread. The worker wet path is compiled and kUseWorkerWetPath is false. This is not a new hall. Concert numbers, the kernel dry law, and Distance stay. The raw Gardner compare of 8 codes was not this letter. From 88.2 kHz up the room is still the FDN. Concert boot log `v3.10.KY`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened. `%TEMP%\naught-v310kg-selftest.txt` read PASS. The window was closed. ui.settings stayed ABC41716D37A280060DC58F48D2EEBFB4A1B60BFE86C3306B7DB631E7C0A3D08. The listening file stayed C2007CC1AF6D198CA0EEB4E87A35DC1728B7F221D9A9A17186E8E5A79660E0E8, 315 bytes, last written 2027-01-01 15:04:50. Its last folder is King Tubbys Meets Rockers Uptown. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,275,968 bytes, 2027-01-01 19:19:12. The title bar string and the concert log string in that file read v3.10.KY. v3.10.KX is not in that file. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KY.exe`, 7,745,528 bytes, 2027-01-01 19:25:24. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup names the setup file and does not name 7,745,528. `NaughtAudioPlayer.iss` names v3.10.KY. The previous wizard stays `Output\NaughtAudioPlayer_Setup_v3.10.KW.exe`, 7,723,191 bytes, 2027-01-01 14:39:34. The previous letter stays 8,243,712 bytes, 2027-01-01 17:35:10. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. The drawing still reads v3.10.KO. Local site labels say desktop v3.10.KY in the specs Build row, the download blurb, and JSON-LD softwareVersion. Nothing was uploaded. Do not say the GitHub download is already KY.
**KX fixed-point desk:** Distance, the tape envelope, console drive, lane drive, and the room mix are Q30. The seat gain is a 1025-entry table of exp2(−d). At 0.00 the seat still does not write the bus. At 1.00 the gain is exact 0.5. The constructor sweep from 0.00 to 1.00 in steps of 0.01 stayed within 128 Q30 counts of the old float law, which is one code of 24-bit. Dome, Hall, and Far stay 0.25, 0.40, and 0.75. The 48 kHz waits stay 144, about 230.4, 432, and 576 samples. The 8 kHz shelf amount stays 0 at 0.00 and 313590827 at 1.00. The 40 ms smoother is one exp per block, then Q30. The tape follower is Q30. Concert lanes still leave compression off, so Analog does not enter that law. Warmth and lane drive are quantized at Q22, because those knobs reach 20 and do not fit Q30. The sample-facing product is Q30. Against the old float formula the constructor worst was 76 counts on console drive, 67 on glue, and 114 on lane drive. The room send stays Q24. Kernel wet, Gardner's 0.18 mix, the FDN scale, the air amount, and the line decay multiply in Q30. Lead's five gain lines stay the float32 formula. A Q30 multiply of those lines missed the existing gate of 4 counts. One-pole and Kaiser coefficient design stay double and run when the rate changes. The open, engage, and wet ramps still call sin or cos, and each 0..1 result is quantized once per block. The width LFO phase stays float. The reverb smoother stays float and is quantized once. Makeup 1.05 is still one quantize of that constant per block. The JUCE store stays the float handoff, and dither is still added on that float buffer. Those leftovers stay. This is not a new hall. Concert numbers, the kernel dry law, and the audible Distance law stay. The raw Gardner compare of 8 codes was not this letter. Concert boot log `v3.10.KX`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened. `%TEMP%\naught-v310kg-selftest.txt` read PASS. The window was closed. ui.settings stayed ABC41716D37A280060DC58F48D2EEBFB4A1B60BFE86C3306B7DB631E7C0A3D08. The listening file stayed C2007CC1AF6D198CA0EEB4E87A35DC1728B7F221D9A9A17186E8E5A79660E0E8, 315 bytes, last written 2027-01-01 15:04:50. Its last folder is King Tubbys Meets Rockers Uptown. The earlier 235DF60D listening file is no longer the live file. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,243,712 bytes, 2027-01-01 17:35:10. The title bar string and the concert log string in that file read v3.10.KX. v3.10.KW is not in that file. No setup was compiled for this letter. `NaughtAudioPlayer.iss` names v3.10.KX. Inno Setup was not run. The wizard on disk is still `Output\NaughtAudioPlayer_Setup_v3.10.KW.exe`, 7,723,191 bytes, 2027-01-01 14:39:34. The previous letter stays 8,230,912 bytes, 2027-01-01 14:27:52. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. The drawing still reads v3.10.KO.
**KW Gardner tail:** At 44.1 and 48 kHz the room tail is a block-float radix-2 FFT. The twiddles follow the same float recurrence and are stored Q30. The nose is a Q30 dot product. Each partition keeps an int32 spectrum and an exponent. The overlap-save tail stays int64 until the 0.18 mix, because a hot impulse exceeds ±2, and that mix is one rounded wide multiply onto the bus. From 88.2 kHz up, and on an Exclusive buffer under 1024 samples, the room is still the FDN. The JUCE store stays the float handoff. An impulse file is still read as float on the message thread and quantized inside loadIR. On 2027-01-01 an offline compare with the previous float engine read 0.000 codes on a short impulse, 4.633 codes on a four-part sine, 0.500 codes on a church impulse with the first 32 taps silent, and 19.297 codes at the worst sample of full-scale noise through a 0.28 impulse (rms 4.152). That noise peak sits near 13, where one float32 step is 8 codes. The same noise was 300.719 codes from a double convolution for this tail and 304.000 codes for the float tail. A 768-part block of 2048 samples finished in 13.33 ms. A 48 kHz callback of that size is 42.667 ms. The offline Gardner test printed ALL PASS. The constructor check passed the wide-multiply identities, an FFT roundtrip at or under 16 codes, and a 1024-tap impulse at or under 8 codes of a double convolution. Concert numbers, Distance, and the kernel dry law stay. Gardner's mix stays 0.18. The first 32 taps stay with the kernel. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. Naught Signature Digital was not recaptured. Concert boot log `v3.10.KW`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened. The window title read v3.10.KW. `%TEMP%\naught-v310kg-selftest.txt` read PASS. The window was closed. The listening file was put back. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,230,912 bytes, 2027-01-01 14:27:52. The title bar string and the concert log string in that file read v3.10.KW. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KW.exe`, 7,723,191 bytes, 2027-01-01 14:39:34. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup names the setup file and does not name 7,723,191. The previous wizard `Output\NaughtAudioPlayer_Setup_v3.10.KT.exe` remains 7,709,688 bytes, 2027-01-01 11:44:30. The previous letter stays 8,223,744 bytes, 2027-01-01 13:42:18.
**KV fixed-point stages:** The Kaiser sample multiply is Q30. The ring and the phase rows are int32. Each output blends two phase rows, sums 128 products in int64, and makes one rounded shift. Float remains where the file sample enters and where the resampler writes its buffer. The entrance rounds in double, on the same scale as the halfband, and it clamps at ±1.5. Bessel and sinc tables are still designed in double, and only when the rate changes. 128 taps, beta 11, cutoff scale 0.88, and 256 phases stay. A native rate and an exact 2:1 do not use Kaiser. On 2027-01-01 the constructor check across 44.1 to 48, 48 to 44.1, 96 to 44.1, and 192 to 48 stayed within one 24-bit code. The live maximum was 0.2403 of a code. The horn duck is a Q30 divide. Its floor is 622770240, the stored 0.58. The live check sat within one count of the double round. Lead energy is integer. On a 1 kHz block at amplitude 0.4 the five gains stay within 4 Q30 counts of the old float energy. Four counts of a gain near 0.03 is about 3.7e-9 linear. Dither noise is an integer triangle. The add stays on the float buffer, after the Q30 store, at the device step. Dry, exact unity, native rate, and no crossfade still return before that add. The live difference on the two seeds was 0. Tape mix, horn mix, and the lightning blend are Q30. A lane compressor uses a Q30 log and power while that lane's compression is on and the ratio is above 1.01. The player sweep's worst point was 0.00108 dB. The offline grid's worst point was 0.001073 dB, at −33.5 dBFS, threshold −60 dB, ratio 10. Concert lanes leave compression off, so a Concert block does not enter that law. Gardner's FFT stays float. Concert numbers, Distance, and the kernel dry law stay. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. Naught Signature Digital was not recaptured. Concert boot log `v3.10.KV`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened. The window title read v3.10.KV. `%TEMP%\naught-v310kg-selftest.txt` read PASS. The window was closed. The listening file was put back. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,223,744 bytes, 2027-01-01 13:42:18. The title bar string and the concert log string in that file read v3.10.KV. No setup was compiled for this letter. `NaughtAudioPlayer.iss` names v3.10.KV. Inno Setup was not run. The wizard on disk is still `Output\NaughtAudioPlayer_Setup_v3.10.KT.exe`, 7,709,688 bytes, 2027-01-01 11:44:30.
**KU halfband multiply:** The exact 2:1 halfband multiply is Q30. Thirty-one taps, the same fold. Float remains where the sample enters and where the buffer is stored. The entrance rounds in double, on the same scale as the desk, and it clamps at ±1.5. A 0.99 sine at 1 kHz, taken from 96 kHz down to 48 kHz, stays within one 24-bit code of the old float multiply. Of 1984 outputs after the warmup, 43 sit on that code. The rms difference is 0.316 of a code. A steady full-scale input stays within half a code, and the gain reads 0.999814. Kaiser keeps its double accumulator. Gardner's FFT stays float. Dither stays at the device word. A native-rate file does not pass through this halfband. Concert numbers, Distance, and the kernel dry law stay. The two spare kernel copies are gone. VoidKernel.cpp stays. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. Naught Signature Digital was not recaptured. Concert boot log `v3.10.KU`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened. The window title read v3.10.KU. `%TEMP%\naught-v310kg-selftest.txt` read PASS. The concert log read v3.10.KU. The window was closed. The listening file was put back. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,209,920 bytes, 2027-01-01 12:57:01. The title bar string and the concert log string in that file read v3.10.KU. v3.10.KT is not the title of that file. No setup was compiled for this letter. The previous setup `Output\NaughtAudioPlayer_Setup_v3.10.KT.exe` remains 7,709,688 bytes, 2027-01-01 11:44:30.
**KT distance seat:** The kernel plate has a fifth row, Distance, from 0.00 to 1.00 in steps of 0.01. 0.00 is today's Concert seat. At that detent the callback does not touch the bus, so the file stays the KS room. Moving off 0.00 does three things together. The direct sound falls by about 6 dB across the whole travel: 0.25 is about 0.8409 (−1.51 dB), 0.40 is about 0.7579 (−2.41 dB), 0.75 is about 0.5946 (−4.52 dB), and 1.00 is 0.50 (−6.02 dB). The file itself is not delayed. The room's first arrival waits up to 12 ms at 1.00, and the late room keeps its level and follows that same wait. A high shelf at 8 kHz takes up to about 3 dB off the highs of the direct sound at 1.00, and it is skipped at 0.00. Early mix stays its own row. Dry/Wet, Reverb Gain, and Wet Output stay their own rows. The kernel dry law stays. Dry and Bypass leave the seat idle. Set the slider before Remaster. Naught Dome stores 0.25, Naught Hall stores 0.40, and Naught Far stores 0.75. Those three voices keep their desks and return the room scales to the Concert hall: early mix 0.14, Dry/Wet 155%, Reverb Gain +1.6 dB, Wet Output +2.2 dB. The other 62 factory voices stay at 0.00. Naught Signature Analog and Naught Signature Digital are unchanged. A user preset saves the slider as seatDistance. A preset with no such key opens at 0.00. Concert kernel wet 0.14, Gardner mix 0.18, makeup 1.05, the width target 1.24, and the high-rate direct level stay. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. Naught Signature Digital was not recaptured. Concert boot log `v3.10.KT`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened. The window title read v3.10.KT. `%TEMP%\naught-v310kg-selftest.txt` read PASS. The pole line read sr48=PASS sr96=PASS metal=PASS air=PASS amounts=PASS cueIdx=PASS airLock=PASS vzLock=PASS widthStays=PASS fdnSend=PASS seatGain=PASS seatDelay=PASS seatShelf=PASS seatBypass=PASS seatDc=PASS seatImpulse=PASS seatFrac=PASS seatAir=PASS. The concert log read v3.10.KT. The window was closed. The listening file was put back. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,205,312 bytes, 2027-01-01 11:42:08. The title bar string and the concert log string in that file read v3.10.KT. v3.10.KS is not the title of that file. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KT.exe`, 7,709,688 bytes, 2027-01-01 11:44:30. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,709,688. The previous setup `Output\NaughtAudioPlayer_Setup_v3.10.KS.exe` remains 7,706,007 bytes, 2027-01-01 11:07:25.
**KS room path:** From 88.2 kHz up, and on an Exclusive buffer under 1024 samples at any rate, the Concert feedback network keeps the direct signal at full level. The late send stays 0.1344, then the small flutter widen. The stereo width target stays 1.24. It no longer walks toward 0.20. At 44.1 and 48 kHz with a normal buffer, Gardner starts at tap 32, where the 32-tap kernel stops, so impulse samples 32 through 255 are in the tail. The limiter measures the sample that just arrived and plays the sample from 64 samples earlier. Threshold −1.8 dB, ceiling −0.3 dB, and the 500 ms release stay. The air tilt stays at its 48 kHz corner, 728.12 Hz, and the 0.048 amount stays. At 48 kHz the stored air coefficient is unchanged. Void-zero keeps the corner its factor has at 48 kHz, about 46 Hz at factor 0.994. The 0.975 and 0.028 gains stay. The kernel dry law stays. Distance is not on the kernel plate. Concert kernel wet 0.14, Gardner mix 0.18, and makeup 1.05 stay. The published Concert hash stays 1892913601591213343. That drawing was not recaptured. Naught Signature Digital was not recaptured. Concert boot log `v3.10.KS`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. On 2027-01-01 the Release exe was opened, wrote PASS to that file, and the pole line read sr48=PASS sr96=PASS metal=PASS air=PASS amounts=PASS cueIdx=PASS airLock=PASS vzLock=PASS widthStays=PASS fdnSend=PASS. The window was closed. The listening file was put back. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The Release exe is 8,192,512 bytes, 2027-01-01 11:06:46. The title bar string and the concert log string in that file read v3.10.KS. v3.10.KR is not in that file. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KS.exe`, 7,706,007 bytes, 2027-01-01 11:07:25. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,706,007. The previous setup `Output\NaughtAudioPlayer_Setup_v3.10.KR.exe` remains 7,703,951 bytes, 2027-01-01 10:50:42.
**KR function letter:** Shared recovery stays on 48 kHz, then 44.1 kHz. When Exclusive is off, Play, the buffer reopen, and startup do not call `initialiseWithDefaultDevices`, and the buffer reopen does not fall through to DirectSound. Exclusive still follows the file rate, and an Exclusive recovery may still use the default device. A stopped callback does not write channel 1 on a mono device. A cue in-point click prefills two chunks at that cue. Sample 0 still prefills two chunks at the start. Restoring Dry keeps saturation ids 4 through 7 (Diode, Crest, FET, Sag). A user preset saves and loads Purity Mode, and it applies the saved kernel early mix instead of forcing 0.10. Cue INDEX accepts 0 and 1 as well as 00 and 01. A Remaster start that finds the writer still busy unlocks the row and does not join it. A cancel that arrives before either final rename, or after the file is already in place, stays a cancel. Concert numbers stay. Distance is not on the kernel plate. The published Concert hash stays 1892913601591213343. That drawing was not recaptured on this letter. Naught Signature Digital was not recaptured. Concert boot log `v3.10.KR`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. The player was not launched for this letter. The Release exe is 8,189,952 bytes, 2027-01-01 10:50:22. The title bar string and the concert log string in that file read v3.10.KR. The quit log still reads `=== FORCE KILL v3.10.HJ ===`. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KR.exe`, 7,703,951 bytes, 2027-01-01 10:50:42. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,703,951. The previous setup `Output\NaughtAudioPlayer_Setup_v3.10.KQ.exe` remains 7,702,784 bytes, 2026-12-27 13:32:29.
**KQ readahead:** At 88.2 kHz and above the readahead ring keeps 5.0 seconds, including 176.4 kHz (882,000 samples) and 192 kHz (960,000 samples). 96 kHz stays 480,000 samples. Below 88.2 kHz the window stays 2.0 seconds. 48 kHz is 96,000 samples exactly. 44.1 kHz asks for 88,200 samples and the 96,000-sample floor holds it at about 2.18 seconds. A seek wipes the valid range and returns. It does not decode, and it does not fill the 5 second ring. The first sound waits for one 32,768-sample PCM chunk on the readahead thread. Cold-load prefill stays about 0.75 seconds. The fill thread still holds about three quarters of the ring, so the steady cushion at 192 kHz is about 3.75 seconds. 352.8 and 384 kHz still clamp to 960,000 samples. DSD decimation stays on the readahead thread. The reader turns 1-bit bytes into 32-bit integer PCM. Those frames are stored as float PCM in the ring. The audio thread only copies those frames into the Q30 desk. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The published Concert hash stays 1892913601591213343. That drawing was not recaptured on this letter. Naught Signature Digital was not recaptured. The Release exe is 8,184,320 bytes, 2026-12-27 13:32:14. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KQ.exe`, 7,702,784 bytes, 2026-12-27 13:32:29. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,702,784. Concert boot log `v3.10.KQ`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. The player was not launched for this letter.
**KP shared mixer:** Unchecking Exclusive opens Windows Shared at 48 kHz, then 44.1 kHz, so other programs can play. The file is resampled to that mixer rate. A Shared open that comes back Exclusive is closed and is not treated as success. A failed Shared open does not reopen Exclusive. Exclusive still follows the file rate. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The published Concert hash stays 1892913601591213343. That drawing was not recaptured on this letter. Naught Signature Digital was not recaptured. The Release exe is 8,184,320 bytes, 2026-12-26 11:19:24. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KP.exe`, 7,702,474 bytes, 2026-12-26 11:19:47. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,702,474. Concert boot log `v3.10.KP`. Constructor selftest filename stays `naught-v310kg-selftest.txt`. The player was not launched for this letter.
**KO m3u cues:** An m3u keeps each cue's start and end, so that cue comes back as its own row. A file with no cue comment still arrives as one row. The skin menu says Luxury Lime. The saved key stays warm. A restored playlist keeps its row count, so the clocks and the duration move. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The sharper voice is named Naught Signature Digital. The plates stay. Naught Digital still loads that voice. The Release exe is 8,182,784 bytes, 2026-12-25 12:37:44. A 6.000 second tone at 48 kHz, amplitude 0.08, through the Concert desk with horn, console, tape, soft clip, the limiter, the kernel, and a loaded impulse, wrote 288,000 frames. The whole file matched the 24-bit codes from that pass. The largest difference was 0.000000060. The first copied sample was 0.0001 seconds from the start. Peak 0.107903. The proof hash was 1892913601591213343. That hash is the earlier matched pass. This rebuild was not substituted for it. Naught Signature Digital was measured on a 1 kHz left-channel sine, right channel silent, no impulse. Device rate 96000.0, src 0, halfband 0, ir 0, os 1. Horn, console, tape, soft clip, the limiter, and the kernel were on. Saturation was tape. Two passes at amplitude 0.25 read THD −54.60 dB and −101.01 dB. Two passes at amplitude 0.995 read THD −19.64 dB and −19.57 dB. Peaks were 0.400916, 0.391249, 0.983636, and 0.983740. Each capture was 240,000 frames. The largest read-back difference was 0.000000060. Those passes are the Dig A and Dig B rows on the existing harmonic charts. The other rows were not recaptured. The setup file is `Output\NaughtAudioPlayer_Setup_v3.10.KO.exe`, 7,701,500 bytes, 2026-12-26 09:41:40. It was compiled and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,701,500. Concert boot log `v3.10.KO`. Constructor selftest wrote PASS to `naught-v310kg-selftest.txt`.
**KN plates and the cue end:** A remaster keeps every stage plate shut. Horn, console, kernel, limiter, tape, and soft clip cannot be opened while the file is writing, and a plate that was already open closes. The WAV is the desk that is already on. That is the sliders, the checkboxes, the voice, saturation, upsample, the master, a loaded IR, and the room. A control that is off is left out. Skin, CPU affinity, and the meter do not change those samples. A cue advances when the playhead reaches its end, without waiting on the clock. An empty cue-sheet name is read back from a .cue in that song's folder. A name that is already on the row stays. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The Release exe is 8,172,544 bytes, 2026-12-24 15:30:44. A 6.000 second tone at 48 kHz, amplitude 0.08, through the Concert desk with horn, console, tape, soft clip, the limiter, the kernel, and a loaded impulse, wrote 288,000 frames. The whole file matched the 24-bit codes from that pass. The largest difference was 0.000000060. The first copied sample was 0.0001 seconds from the start. Peak 0.107903. Concert boot log `v3.10.KN`. Constructor selftest wrote PASS to `naught-v310kg-selftest.txt`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KN.exe`, 7,698,183 bytes, 2026-12-24 15:31:33, compiled from this exe and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The copy of this README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,698,183.
**KM cue replay:** Play after a cue that has finished, or Play in the last second of that cue, starts that cue again. A pause earlier in the cue still resumes there. A plain file in its last second still starts at the beginning. A remaster whose start sits in the last second of the file stays on that start. A cue shorter than half a second advances when it ends. After a cue remaster, the row moves on once the playhead is past that cue. A shared remaster of a row that was not already open does not write the click blend into the file. A file credit does not replace a cue-sheet name that is already on the row. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The Release exe is 8,160,256 bytes, 2026-12-24 15:13:43. A 6.000 second tone at 48 kHz, amplitude 0.08, through the Concert desk with horn, console, tape, soft clip, the limiter, the kernel, and a loaded impulse, wrote 288,000 frames. The whole file matched the 24-bit codes from that pass. The largest difference was 0.000000060. The first copied sample was 0.0001 seconds from the start. Peak 0.107903. Concert boot log `v3.10.KM`. Constructor selftest wrote PASS to `naught-v310kg-selftest.txt`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KM.exe`, 7,693,086 bytes, 2026-12-24 15:15:27, compiled from this exe and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The copy of this README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,693,086.
**KL open, stop, and quit:** Sort while Remaster is opening the track still follows that file and that cue, and the remaster continues. Stop during a capture unlocks the row as soon as you press it. The billboard comes down. The writer finishes on its own thread and does not replace the WAV you chose. Pressing Remaster again while that copy is still finishing waits. The window does not join the writer. Closing the window while the next track is already playing releases that track. Closing the window also cancels a remaster that has not published. A quit that lands between the two renames puts the chosen file back. An Exclusive handoff into a cue fills that cue on the prep thread before the next track is marked ready. The join still starts at that cue. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The Release exe is 8,160,256 bytes, 2026-12-24 14:58:25. A 6.000 second tone at 48 kHz, amplitude 0.08, through the Concert desk with horn, console, tape, soft clip, the limiter, the kernel, and a loaded impulse, wrote 288,000 frames. The whole file matched the 24-bit codes from that pass. The largest difference was 0.000000060. The first copied sample was 0.0001 seconds from the start. Peak 0.107903. Concert boot log `v3.10.KL`. Constructor selftest wrote PASS to `naught-v310kg-selftest.txt`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KL.exe`, 7,693,374 bytes, 2026-12-24 14:59:40, compiled from this exe and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The copy of this README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,693,374.
**KK remaster stay:** Remaster still locks the highlighted row and the desk until the billboard reaches 100%. Stop is the only cancel. The tape plate stays closed while that lock is on, and a lane edit does not publish. Sort stays usable. If you sort while Remaster is opening the track, the lock follows that row and that cue. Stop during the re-read does not replace the WAV you chose. A replace that fails does not delete that file. Stop at a gapless join does not start the next song. A shared gap is not written into a passing remaster. A cue boundary opens off the window thread, without the click mute and without the eight-second hold. A file that hands off into a cue starts at that cue. Right-click Play and Remove follow that span, not only the path. The WAV is still that live pass. Playing it inside Naught runs the desk again. The comment and the software field both read Remastered with Naught Audio Player Created by Timothy Hart Branton JR. Dry and the Concert desk are unchanged. Sixty-five factory voices stay. The Release exe is 8,159,232 bytes, 2026-12-24 14:23:54. A 6.000 second tone at 48 kHz, amplitude 0.08, through the Concert desk with horn, console, tape, soft clip, the limiter, the kernel, and a loaded impulse, wrote 288,000 frames. The whole file matched the 24-bit codes from that pass. The largest difference was 0.000000060. The first copied sample was 0.0001 seconds from the start. Peak 0.107903. Concert boot log `v3.10.KK`. Constructor selftest wrote PASS to `naught-v310kg-selftest.txt`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KK.exe`, 7,693,923 bytes, 2026-12-24 14:25:48, compiled from this exe and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The copy of this README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,693,923.
**KJ remaster lock:** Remaster writes the samples the device is playing on that pass. Horn, console, tape, soft clip, the limiter, the kernel, and a loaded room are in the file when those controls are on. A control that is off is left out. Dither is the last change before the device, and it is in the file. The player stays locked on that row and that desk until the billboard reaches 100%. Stop is the only cancel. Next, Previous, a playlist click, a drop, a seek, and a desk switch do nothing while that lock is on. Playback stays on that row. When the row finishes, the file closes at 100% and the lock comes off, so the album can move on. Closing the window still quits. Skin, resize, export, save preset, and Sort stay usable. Set the desk before pressing Remaster. Stop, set the desk, and press Remaster again to change your mind. Remaster starts at the beginning of the highlighted track. A cue row starts at that cue. The WAV is that live pass. Playing that WAV inside Naught runs the desk again. A failed or cancelled remaster does not replace the file you chose. The comment and the software field both read Remastered with Naught Audio Player Created by Timothy Hart Branton JR. The crossfade box still starts checked at 0.3 s. Unchecked is gapless, and the billboard says Gapless. Checked, it says Crossfade: ON. A cue album that is the whole playlist stops at the last row. A file with no cue still wraps to the first row. The Release exe is 8,154,112 bytes, 2026-12-24 11:36:59. A 6.000 second tone at 48 kHz, amplitude 0.08, through the Concert desk with horn, console, tape, soft clip, the limiter, the kernel, and a loaded impulse, wrote 288,000 frames. The whole file matched the 24-bit codes from that pass. The largest difference was 0.000000060. The first copied sample was 0.0001 seconds from the start. Peak 0.107903. Concert boot log `v3.10.KJ`. Constructor selftest wrote PASS to `naught-v310kg-selftest.txt`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KJ.exe`, 7,691,210 bytes, 2026-12-24 11:44:09, compiled from this exe and not run. Inno Setup 7.0.0-preview-2 prints that this preview is not for a production installer. The copy of this README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,691,210.
**KI unlimited list and a sort button:** The playlist has no song ceiling. One button under the current-song path names the next sort. At rest it reads Sort Artist. Each press applies that sort, then the label moves on through Sort Album, Sort Genre, Sort Title, Sort Year, Sort Track, Sort Folder, Sort Shuffle, and Sort Added. The song that is playing stays put. A drive root such as C:\ can be watched. Windows, Program Files, AppData, and the other system folders are left out. The list column is a little wider and a little taller. A cue track number is kept, so Track sort can use the sheet. A loose audio file already named by a cue is not added again. A cue row starts at that track. Dry and the Concert desk are unchanged. The sort button uses the same glass as Remove and Clear. Remaster shows Remaster NN% across the billboard while it writes, and it saves the 24-bit WAV only after the header is finished, so the file plays. The WAV comment is Remastered with Naught Audio Player Created by Timothy Hart Branton JR. With crossfade off, the last sample of a song is followed by the first sample of the next one. There is no blend and no silence gap, and the desk stays up. The box starts checked, at 0.3 s. That is the signature start. Uncheck it and the billboard says Gapless. Check it and the billboard says Crossfade: ON. The listening file keeps the last choice. Loading Signature sets the length and does not force the box. The Release exe is 8,145,408 bytes, 2026-12-24 10:27:22. A published remaster WAV stored that comment in the comment field and the software field. Concert boot log `v3.10.KI`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KI.exe`, 7,686,491 bytes, 2026-12-24 10:27:41, compiled from this exe and not run. The copy of this README packed inside that setup was written before this byte count was known, so that packed copy does not name 7,686,491.
**KH cue sheets and a watched folder:** A .cue that is dropped, opened with Load Audio, or found in a watched folder becomes one playlist row per track. The row shows the sheet credit. Playback starts at that track and moves to the next row at the track end. The last track plays to the end of the file. The path row is a box. Type a folder path and press Enter to watch that folder. Load Audio, Load Folder, and a drop add songs and leave that box alone. A second box under it shows the current song's path. Click that box to watch the song's folder. New songs in the watched folder are added and do not start playback. Empty the watch box to stop the watch. The songs stay. Remove deletes the selected track. Clear Playlist empties the list, and it also empties the watch box. One folder is watched at a time. The Release exe is 7,962,112 bytes, 2026-12-22 15:57:18. Concert boot log `v3.10.KH`. The setup file is `NaughtAudioPlayer_Setup_v3.10.KH.exe`, 7,633,971 bytes, 2026-12-22 15:59:20, compiled from this exe and not run. The copy of this README packed inside that setup was written before this size was known.
**KG Dry identity:** When Dry is on, the master is exact unity for the whole block, the file rate matches the device, and no crossfade is running, the callback is the file's codes and dither is not added. That holds for a 16-bit device, a 24-bit device, and a wider device. Any other gain, including a ramp that is still moving, a resampler, a running crossfade, or the desk, still dithers. The crossfade checkbox sits on the crossfade row. Off, the album end uses the live handoff instead of the blend. The strip reads `Dry · bit perfect` on that path, and `Dry · plain` on every other Dry path. This is that one path. It is not the whole player, and it is not native DSD. The Release exe is 7,919,104 bytes, 2026-12-20 23:04:27. Concert boot log `v3.10.KG`. A local site chapter, Measure, records the Dry identity test from the 22:31 build of this same path. The 96 kHz sine, resampler off, peak 0.250000, matches all 192,000 frames on both channels. The second pass is the same samples. The Dry impulse matches all 384,000 frames on both channels. THD is −142.8 dB and THD+N is −138.4 dB, which is the source sine. A second sine, amplitude 0.995, was captured on 2026-12-21 from this exe at 96 kHz with the resampler off. Peak 0.995000. All 192,000 frames on both channels match, and the second pass is the same samples. THD is −162.5 dB and THD+N is −142.2 dB, which is that sine. The harmonic sum is the lowest this 24-bit word gave the test. The band sum stays the rounding spread across 20 Hz–20 kHz. The same exe played that amplitude 0.995 sine through Bypass, two Signature passes, Valve, Round, Chest, Edge, and Swell on 2026-12-21. The limiter holds those voices. Peaks are 0.983730, 0.983714, 0.983723, 0.983781, 0.983812, 0.982261, 0.983754, and 0.960107. No sample reaches the 24-bit rail. THD is −19.4, −21.2, −19.9, −19.7, −19.0, −21.3, −17.3, and −19.6 dB. THD+N matches those figures at 0.1 dB. The energy stays odd. On this sine the two Signature passes are not the same waveform. After those measured seconds are lined up, 288 samples apart, the largest sample difference is 0.070. Swell on the amplitude 0.25 sine stays peak 0.400185, THD −52.0 dB, THD+N −51.7 dB. The amplitude 0.25 Signature passes stay the earlier files. York was not recaptured. The head of the file matches the callback to 0.000000000. Bypass, with the desk on, still dithers: peak 0.391273, THD −58.5 dB, head match 0.000000060. On the amplitude 0.25 sine, Signature's two passes are still not the same waveform. Not a converter loopback. The setup file is `NaughtAudioPlayer_Setup_v3.10.KG.exe`, 7,622,491 bytes, 2026-12-21 14:31:51, compiled from this exe and not run. Not published.
**KF desk and the path strip:** The folder path is a box above the playlist. Type a path and press Enter to watch that folder. Load Audio, Load Folder, and a drop add songs and leave that box alone. The box under it shows the current song. Click it to watch that song's folder. Empty the watch box to stop watching. That watch does not start playback. The song list uses the full column. Remaster sits above Remove and Clear. In and Out, beside Find, read and write an m3u with the saved row and playhead, and that import does not start playback. Find text, the caret, the combo focus ring, and the menu highlight follow the skin. The playing row stays yellow. A row shows the extension only when that stem is already in the list, and the tooltip is always the full filename. The rate stored with the row paints on the right. Paint does not open the file. Click the vertical L/R meter to clear the peak hold. The strip under Prev and Next names the live path, on two lines when the path is long. Stages are separated by a middle dot. Gardner or FDN is named only while that tail is in the samples, and neither is named when no IR is loaded. Dry Mode reads `Dry · plain` when the file rate matches the device, and adds `SRC halfband`, `SRC Kaiser`, or `SRC juce` when a resampler is running. With the desk on, the strip lists Signature, that SRC token when it is active, then only the stages that are on, and `OS xN` only while those soft-clip stages are in the samples. The selected depth stays live while a resampler is running. A late callback still sheds it for a short hold, and the strip drops the OS name while the hold is at zero. Remaster, above Remove and Clear, writes a 24-bit WAV of the live callback from the start of the song. A loaded IR is in that file when Bypass Reverb is off. With the room on, the file carries DC removal, void zeroing, the lattice, lightning, the lead, the early FIR, air, emotion, the halo, and the 4D field. Gardner is in the file at 44.1 and 48 kHz. From 88.2 kHz up, the file carries the Concert FDN. Dither is the last write. The 24-bit pack rounds at 2^23, the same round Exclusive 24-bit output uses. A control that is off is left out. The WAV comment is Remastered by Naught Audio Player created by Timothy Hart Branton JR. Replay of that file is this desk. Playing that WAV here runs the desk again. A DSD row adds the PCM landing. Output stays PCM. This is not a bit-perfect path and it is not native DSD. Concert numbers stay. Sixty-five factory voices stay. The strip takes the hover and shows that tip. Remaster, Remove, Clear, In, Out, Prev, and Next, and the Peak / LUFS / Corr bar are frosted glass. Find is solid black. Load Audio, Load Folder, Load IR, and Play open only a crack. The art well is a square on the column width and lines up with the top of Load Audio. One picture shows the whole sleeve and keeps its shape. It reads the picture in the file, or cover.jpg, folder.jpg, or AlbumArt.jpg in that folder, and it stays empty when the song has no picture. Clicking the well does not start the song. Remaster and the rows under the well move down with it. Prev, Next, and the strip stay put. The left column stays clear of the skin combo. The Release exe for this pass is 7,917,056 bytes, 2026-12-20 20:27:08. Concert boot log `v3.10.KF`. A local site chapter, Measure, records the Dry count test on that exe. After 50 ms, 76.3% of the left-channel samples match the source, 11.8% are one count low, and 11.9% are one count high. The silent right channel sits on zero for 75.1% of samples, with 12.3% one count low and 12.6% one count high. Dither is still the last write, so the file is not an identical copy. The two Signature passes are not the same waveform. Not a converter loopback. The setup file is `NaughtAudioPlayer_Setup_v3.10.KF.exe`, 7,621,495 bytes, 2026-12-20 20:36:42, compiled from this exe and not run. Not published.
**KE last empty seats:** Twenty-four voices fill the curve-and-region seats that were still empty. Latch, Beam, Rail, and Plush keep an even concert ladder on the diode, the crest, the FET, and sag. Clear, Plain, Level, Crisp, and Ease keep an even open desk on the tube, the diode, the crest, the FET, and sag. Dusk, Shade, and Hush keep an even veiled desk. Hull puts the tube on the bottom. Core puts the FET on the body. Waist crests the middle. Gleam and Spire drive the upper lanes on tape and crest. Bow, Grin, Arch, and Span are the smile. Bind, Clamp, and Grip hold every lane. Sixty-five factory voices. The first forty-one stay. Concert Hall wears signal yellow. The hall picture keeps the wood-and-black stacks and hangs a classic vertical line array. Look only. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.KE.exe`. Concert boot log `v3.10.KE`.
**KD Concert Hall:** A fourth skin. Same seat, looking at a horn array across a wooden stage. Luxury plates, champagne gold. The desk skin’s label is Control Room Amber. Luxury Warm stays the default. Concert Hall, Control Room Amber, and No Background stay on the next launch. CosmoNaught Cyan stays this session only. Look only. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.KD.exe`. Concert boot log `v3.10.KD`.
**KC Control Room amber:** Control Room keeps the luxury plates and wears a hot amber accent. Luxury Warm stays lime. CosmoNaught Cyan stays cyan. Luxury Warm stays the default. Look only. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.KC.exe`. Concert boot log `v3.10.KC`.
**KB skin apply:** Choosing Control Room paints that room. Remove and Clear Playlist follow the skin colour, so CosmoNaught Cyan writes those two in cyan. Control Room keeps the Luxury Warm plates and the lime theme. Luxury Warm stays the default. Look only. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.KB.exe`. Concert boot log `v3.10.KB`.
**KA Control Room:** A third skin. Same seat as Luxury Warm and CosmoNaught Cyan, looking over the console into the live room. Luxury Warm stays the default. Control Room stays on the next launch. CosmoNaught Cyan stays this session only. No Background still stays. Lime frames stay on Control Room. Look only. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.KA.exe`. Concert boot log `v3.10.KA`.
**JZ remaining lane seats:** Soft Clip does not gain a new curve. Eight voices join the thirty-three. **Wool** sags the low mids and leaves the top quiet. **Pinch** sags the middle and holds only those lanes. **Haze** sags the upper lanes and keeps that lift soft. **Floor** sags the lowest lanes and rolls the top away. **Arc** sags the lows and the highs and tucks the middle. **Glint** runs the diode through the high lanes and holds only those peaks. **Anchor** runs the diode through the low lanes. **Keel** crests the lowest lane and holds only that lane. The first thirty-three stay. Buffer, Exclusive, upsample, and the two masters stay. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.JZ.exe`. Concert boot log `v3.10.JZ`.
**JY desk, tape, and amp seats:** Soft Clip adds **Sag**, a bend that sits softer than the diode. Sixteen voices join the seventeen. **Swell** sags the peaks and holds every lane lightly. **Shelf** lifts the lows and the highs. **Weight** pushes the low mids. **Punch** puts the FET on the middle and lets the limiter snap. **Bus** holds every lane harder. **Coil** opens the top through the tube. **Grain** holds the upper mids with the FET. **Bottle** keeps a short warm tube. **Broadcast** stays clean with a very light hold. **Desk** holds the middle with the tube. **Fat** thickens the middle through the diode. **Oxide** bumps the lowest lanes and rolls the top. **Triode** lets the tube bloom. **Firm** puts the FET on the lows. **Receiver** is a darker smile. **Glow** rolls the high lanes down over a warm tube. The first seventeen stay. Buffer, Exclusive, upsample, and the two masters stay. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.JY.exe`. Concert boot log `v3.10.JY`.
**JX saturation and seven voices:** Soft Clip adds **Diode**, **Crest**, and **FET** beside Tape and Tube. Tape and Tube stay the same curves. Seven voices join the ten. **Naught Glue** keeps the concert and lays a light hold across every tape lane. **Naught Valve** keeps that same concert and runs the desk through the tube. **Naught Round** pulls the hall in and lets the diode round a thicker low mid. **Naught Chest** drives the low mids into the crest. **Naught Edge** runs the upper lanes through the FET and holds only those peaks. **Naught Dome** sets a larger warm room and crests only the loudest peaks. **Naught Press** holds the middle lanes through the diode and leaves the bass and the air alone. The first ten stay. Buffer, Exclusive, upsample, and the two masters stay. Concert numbers stay. The setup file is `NaughtAudioPlayer_Setup_v3.10.JX.exe`. The wizard and Apps & Features show that same letter. Concert boot log `v3.10.JX`.
**JW filename rows:** A playlist row shows the filename. The stored Title - Artist stays on the track for Find, and the billboard still shows it while a song is playing. Paint, hover, and a click do not open the file. Concert numbers stay. A click still keeps the Exclusive client. The setup file is `NaughtAudioPlayer_Setup_v3.10.JW.exe`. The wizard and Apps & Features show that same letter. Concert boot log `v3.10.JW`.
**JV time left, Find, row titles, and voice sentences:** The clock on the right of the seek bar is time left. The left clock stays elapsed / length. An empty player stays `0:00 / 0:00` and `0:00`. Find matches the title, the artist, and the filename. Enter walks the next hit and does not start the row. A miss while a song is playing leaves the Title - Artist billboard alone. Each playlist row can show Title - Artist from a credit stored with the list. Paint, hover, and a click do not open the file. Choosing a factory voice shows one sentence about that voice, then a song returns the billboard to Title - Artist. Concert numbers stay. A click still keeps the Exclusive client. The setup file is `NaughtAudioPlayer_Setup_v3.10.JV.exe`. The wizard and Apps & Features show that same letter. Concert boot log `v3.10.JV`.
**JR remembered voice:** The player opens on the last factory voice you chose. That name is the `voice` attribute on `NAUGHT_LISTENING.state`. An empty attribute, and a fresh install, still open on **Naught Signature Analog**. Choosing Analog stores that name. Warm, Digital, Close, Hall, Far, Slam, Veil, Spark, and Voice come back through their designed plates. Buffer, Exclusive, upsample, and the two masters stay where they are. A saved variation is not applied on its own. Concert numbers stay. Concert boot log `v3.10.JR`.
**JQ Concert name:** The everyday Concert voice is **Naught Signature Analog**. **Naught Digital** is the sharper voice beside it. The plates are the same Concert numbers. An older file named Naught Signature Sound still loads Concert, and the combo shows Naught Signature Analog. Ten voices remain the list. Concert boot log `v3.10.JQ`.
**JP five more voices:** **Naught Far** opens the room while early mix stays at 0.14, so the kernel is not already pinned the way Hall pins it. **Naught Slam** drives the low tape lanes hard enough to hear, with compression on the bottom two lanes only. **Naught Veil** puts the rolloff inside the high lanes, so the top actually falls. **Naught Spark** drives the high lanes and uses Tube on the peaks. **Naught Voice** drives the mid lanes and keeps a short room. The first five stay. A near-silent stack is Dry Mode, not an eleventh preset. Ten is the ceiling. Concert numbers stay. Concert boot log `v3.10.JP`.
**JO factory voices:** The preset list is five designed sounds. **Naught Signature Sound** is Concert, and that is still what the player opens on. **Naught Digital** is the sharper, faster, drier voice: less warmth, a short limiter release, a higher limiter threshold, and a short room, with Horn, Console, and Kernel still on. **Naught Close** sits nearer the cabinet. **Naught Hall** opens the room. **Naught Warm** thickens the desk. Deep Naught is retired. These four set the live plates. They leave the buffer, Exclusive, the upsample choice, and the two masters where they are. Save under a new name to keep a variation. A factory name always reloads its designed voice. Concert numbers stay. Concert boot log `v3.10.JO`.
**JN place, find, and one window:** The list comes back on the row you left, and Play continues from that playhead. It does not start by itself. Startup still opens Exclusive the same way an empty window does. Stop stores that Exclusive playhead. A restored file that is not on disk is counted in the status line, and that line stays up. If the next file in a playing album will not open, the player skips that one row, leaves Exclusive open, and names the file. A second failure at that boundary stays put. Title - Artist also reads WAV, AIFF, M4A, OGG, Opus, and WMA. The Find box above the list highlights a loaded filename and does not start it. A second launch raises the window that is already open. Concert numbers stay. Concert boot log `v3.10.JN`.
**JM remove, row menu, and title credit:** Remove sits on the left of the bar above the playlist and drops the highlighted row. The song keeps playing unless that row is the one playing. Right-click a loaded row for Play, Remove, or Show in Explorer. The right-click itself does not start the row. While a file is playing, the billboard shows Title - Artist when the file has those tags, and the filename when it does not. The index and the DSD landing stay. Delete and Backspace still remove one highlighted row. Neither key empties the list. Clear Playlist is still the only control that empties the list. Concert numbers stay. Concert boot log `v3.10.JM`.
**JL playlist memory, delete, and DSD reasons:** The playlist, the last folder, and Master Wet and Master Dry come back on the next launch. Press Play. That restore does not start the song and does not open Exclusive by itself. Delete or Backspace removes the highlighted row and does not start the next one. A folder that already has songs plus album subfolders also picks up the audio in those subfolders, one level down. An empty folder still walks the whole tree. A DSD file that will not open says why: mono, multichannel, DST, or a rate that lands on neither 176.4 nor 192. The Naught Multi-Band Tape title closes that plate. The checkbox stays as it is. Load IR stays PCM, including a refusal of DSD. Concert numbers stay. Concert boot log `v3.10.JL`.
**JK 48 kHz-family DSD at 192:** Stereo DSF and uncompressed DFF in the 48 kHz family integer-divide to 192 kHz PCM and play through Concert. The two-stage Kaiser, the 20 kHz pass, the 21 kHz stop, the Sony DSF bit order, and the SACD ×2 are the same as the 176.4 path. 44.1-family DSD still lands at 176.4. The billboard says DSD as 192 PCM or DSD as 176.4 PCM. DST, mono, multichannel, and rates that divide onto neither landing do not open. Load IR stays PCM. Concert numbers stay. The pointer turns into a hand on six stage names, and only on the words. Click the name to open that plate. Click it again, or Close, to put the plate away. The checkbox only turns the stage on or off. The six names are **Naught Horn** (Air, Bite), **Naught Console** (Presence, Drive), **Naught Kernel** (Early mix, Dry/Wet, Reverb Gain, Wet Output), **Naught Limiter** (Threshold, Ceiling, Release), **Naught Multi-Band Tape** (the seven bands), and **Soft Clip Dry** (Warmth Drive, Tape or Tube). Concert boot log `v3.10.JK`.
**JF DSD as 176.4 PCM:** Stereo DSF and uncompressed DFF open as 176.4 kHz PCM and play through the existing Concert stack. A Kaiser low-pass runs on the readahead thread, one block at a time. A seek starts that filter again from the file bits. The billboard says DSD as 176.4 PCM. This is a conversion, not bit-perfect DSD. DST, mono, multichannel, and rates that do not divide evenly onto 176.4, including 48 kHz-family DSD, do not open. 88.2 is not the landing. 192 is not the landing. Load IR stays PCM. Concert detents are unchanged. Concert boot log `v3.10.JF`.
**JG DSD slope, playlist drag, and the title:** The DSD low-pass stays at 0 dB through 20 kHz and is about 110 dB down by 30 kHz. Horn, Console, Soft Clip, and tape glue then see an audio-band file. Those Concert numbers are unchanged. Hold a playlist row and drag it. A short click still plays. A drag does not start that row, does not stop what is playing, and does not reopen Exclusive. The title bar reads **Naught Audio Player v3.10.JG  ·  Created by Timothy Hart Branton JR**. Concert boot log `v3.10.JG`.
**JH DSD level, treble, and drag fixes:** DSF bytes are read least-significant bit first, which is the Sony order. The decimator stays at 0 dB through 20 kHz and is about 110 dB down by 21 kHz. SACD 0 dB is 50 percent modulation, so the PCM is 6 dB louder than JG. Horn, Console, Soft Clip, and tape glue keep their Concert numbers. A drag on the scrollbar does not reorder a row. The list stays where the drop left it. A drag does not cut a crossfade that is already ending. A failed crossfade commit releases that busy lock. A drag does not reopen Exclusive. The title bar reads **Naught Audio Player v3.10.JH  ·  Created by Timothy Hart Branton JR**. Concert boot log `v3.10.JH`.
**JJ Add to the playlist:** Load Audio and Load Folder add to the list. The songs already there stay. A song that is already playing keeps playing, and Exclusive stays open. An empty list still loads the first file and waits for Play. Loading the same folder twice appends a second copy. Clear Playlist is how you empty the list. Concert numbers stay. The title bar reads **Naught Audio Player v3.10.JJ  ·  Created by Timothy Hart Branton JR**. Concert boot log `v3.10.JJ`.
**JI Clear Playlist:** Clear Playlist sits above the list, solid black like Prev and Next. It empties the list, stops playback, blanks the clocks and the waveform, and leaves Exclusive open. Play then asks for a file instead of resuming the old song. A folder scan or a click that was already in flight cannot put the list back. A load that attaches while the detach is still running keeps that file. A crossfade that is already finishing cannot paint the old song onto a cleared list. Load Audio, Load Folder, drop, drag, and a short click still work. Concert numbers stay. The title bar reads **Naught Audio Player v3.10.JI  ·  Created by Timothy Hart Branton JR**. Concert boot log `v3.10.JI`.

---

## Third-party feedback — bugs squashed (HJ / HK)

Feedback from the first external test (Exclusive toggle, UI scale, system audio, missing plain-language control docs). What shipped in response:

| Report | Status | What we did |
|--------|--------|-------------|
| **Dry at exact unity still added dither.** | **Changed (KG)** | When Dry is on, the master is exact unity for the whole block, the rate is native, and no crossfade is running, the callback is the file's codes. Any other gain, a ramp through the detent, a resampler, a running crossfade, or the desk, still dithers. The strip reads Dry · bit perfect on that path for every device word. The crossfade checkbox can turn the album blend off. |
| **The playlist had no folder column, no playlist file, and no live path line.** | **Changed (KF)** | A library column and m3u In/Out append songs and do not start them. Find, the caret, and menu highlight follow the skin. A shared stem shows its extension. The stored rate paints on the row. Clicking the L/R meter clears the peak hold. The strip under Prev and Next names the live path. SRC is named only while a resampler is running. Dry reads Dry · plain when the rates match. Output stays PCM. The skin label is Concert Hall Yellow. Concert numbers stay. |
| **Twenty-four curve-and-region seats were still empty, and Concert Hall was champagne gold.** | **Changed (KE)** | Those twenty-four voices are in the list. Concert Hall wears signal yellow. The hall picture hangs a classic vertical line array over the wood-and-black stacks. The first forty-one stay. Look only. Concert numbers stay. |
| **The hall picture was not a skin, and the desk skin was still named Control Room.** | **Changed (KD)** | Concert Hall is a fourth skin: luxury plates, champagne gold, and it stays on the next launch. The desk skin’s label is Control Room Amber. Luxury Warm stays the default. Look only. Concert numbers stay. |
| **Control Room used the Luxury Warm lime.** | **Changed (KC)** | Control Room keeps the luxury plates and wears a hot amber accent. Luxury Warm stays lime. CosmoNaught Cyan stays cyan. Look only. Concert numbers stay. |
| **Choosing Control Room did nothing, and Cosmo left Remove and Clear Playlist green.** | **Fixed (KB)** | The skin combo applies Control Room. Remove and Clear Playlist follow the skin colour, so CosmoNaught Cyan writes those two in cyan. Control Room keeps the Luxury Warm plates and the lime theme. Look only. Concert numbers stay. |
| **The two photo skins were the listening room and the alien room.** | **Changed (KA)** | Control Room is a third skin: the same seat, looking over the console into the live room. Luxury Warm stays the default. Control Room stays on the next launch. CosmoNaught Cyan stays this session only. Look only. Concert numbers stay. |
| **Sag, diode, and crest still had open lane seats.** | **Changed (JZ)** | Eight voices join the thirty-three. Wool, Pinch, Haze, Floor, and Arc are the sag seats. Glint and Anchor are the diode high and low seats. Keel is the crest on the lowest lane. Soft Clip does not gain a new curve. The first thirty-three stay. Concert numbers stay. A click still keeps Exclusive. |
| **The seventeen voices still left the desk, tape, and amp seats empty.** | **Changed (JY)** | Sag joins Diode, Crest, and FET. Thirty-three factory voices. Swell, Shelf, Weight, Punch, Bus, Coil, Grain, Bottle, Broadcast, Desk, Fat, Oxide, Triode, Firm, Receiver, and Glow. The first seventeen stay. Concert numbers stay. A click still keeps Exclusive. |
| **Soft Clip was only Tape or Tube, and ten voices were the list.** | **Changed (JX)** | Diode, Crest, and FET sit beside Tape and Tube. Seventeen factory voices. Glue holds every tape lane. Valve keeps the concert on the tube. The first ten stay. Concert numbers stay. A click still keeps Exclusive. |
| **Right clock repeated the length. Find was the filename only.** | **Changed (JS / JT / JV / JW)** | The right clock is time left. Find matches title, artist, and filename, and a miss while playing leaves the billboard. A playlist row shows the filename. Each factory voice has one descriptive sentence, then the song returns the billboard to Title - Artist. Concert numbers stay. A click still keeps Exclusive. |
| **Exclusive OFF while playing → static / garbage** | **Fixed (HK / HO / HP)** | Mode switch **stops**, reopens, rebuilds transport. **HO/HP:** if you were playing, it **auto-resumes** after Shared or a **live** Exclusive client is up. Exclusive ON will not run a second native-rate reopen on that Play (that was the static path). Billboard says **will resume**, not press Play, when resume is armed. |
| **Illegal characters on status billboard after Exclusive toggle** | **Fixed (HK / HS)** | Fancy punctuation (em-dash, curly quotes) still maps to ASCII. **HS:** real letters (CJK, accents) stay on the billboard; they are no longer stripped. |
| **Exclusive resume still corrupted after stop-then-Play** | **Fixed (HK)** | After mode switch: full `attachTransportWithRatePolicy` rebuild; Play forces rebuild flag if needed; position saved to resume cleanly. |
| **UI lag scaling to 2K / fullscreen** | **Fixed (JD)** | The window scales the 1152×900 picture. Maximize fits the monitor without stretching. A resize does not reflow the controls or resample the room on every size step. HJ had locked the size to stop that lag. |
| **Other apps lose sound while Exclusive is on** | **Expected** | WASAPI Exclusive takes the device. Documented below. |
| **Other apps stay dead after quitting NAUGHT** | **Fixed (HJ)** | Quit path calls **`closeAudioDevice`** so exclusive is released before process exit. |
| **Controls not explained for non-audiophiles** | **Documented (this section)** | Full plain-language guide to every button, slider, toggle, and combo below. |
| **DSD playback quiet, with grain left in the treble** | **Fixed (JH)** | DSF bytes are read least-significant bit first. The decimator is flat through 20 kHz and about 110 dB down by 21 kHz. SACD level is aligned by 6 dB. Concert numbers stay. A scrollbar drag does not reorder, and a drag does not cut a crossfade that is already ending. |
| **No way to empty the playlist** | **Fixed (JI)** | **Clear Playlist** sits above the list. It empties the list, stops playback, blanks the clocks and the waveform, and leaves Exclusive open. Play then asks for a file. |
| **Load Audio and Load Folder replaced the playlist** | **Fixed (JJ)** | **Load Audio** and **Load Folder** add to the list. A playing song keeps playing, and Exclusive stays open. An empty list still loads the first file and waits for Play. **Clear Playlist** is how you empty the list. |
| **Hard freeze on click-next (sometimes with knobs at the same time)** | **Fixed (HU)** | Live playlist click no longer `closeAudioDevice` / Exclusive rate-ladder. Finite mute (was a 1e6 latch). No Concert DSP on the UI thread. Audio callback does not read sliders. Natural album xfade unchanged. |
| **Freeze on the last playlist row** | **Fixed (HV / HW / HX / HY / HZ / IA / IB / IC / ID / IE / IF / IG / IH / II / IJ / IK)** | **IK:** wrap-next is not a TimeSlice client (JUCE spun at 0 wait with two clients). Fill waits ≥5 ms. IJ 30 s decoder still off; commit still off-UI. |
| **Quiet click/pop on manual track switch** | **Fixed (HV / HW / HX)** | HV kept mute through attach. HW held last sample + cosine join. **HX:** one join after load (HW remuted 4 blocks after start → double pop). |
| **Double pop at natural wrap last→0** | **Fixed (IL)** | Steal wrap-next (pin playhead). One hold-join + one wet open. No rebuild / seek wipe / remute-from-zero. |
| **Multi-Band Tape panel look** | **Shipped (HJ)** | Widescreen panel background from `GUI/68.jpg` (embedded 1152×628, contain + veil). |
| **Bad file said “ready”; bad click moved the yellow row** | **Fixed (IS)** | A file that will not open does not claim ready. A failed click puts the row back on the song that is still playing. One slider readout. Limiter knobs match the live floors. |
| **Dry click did not stick** | **Fixed (IT)** | Touching a stacked toggle or Saturation while Dry is on exits Dry, restores the snapshot, and keeps that new position. |
| **Seek while Exclusive could lock the window** | **Fixed (IU)** | The seek bar reads the clock and applies the jump on a worker. |
| **7-band panel did not change the sound** | **Fixed (IV)** | Sub through Air drive, compression, and roll-off run live in Q30 after Warmth glue. |
| **Room sliders did not move the hall** | **Fixed (IX)** | Dry/Wet, Reverb Gain, and Wet Output scale the early kernel and the Gardner tail. Concert positions stay the current hall. |
| **Stop during a crossfade left the blend up** | **Fixed (IY)** | Stop, and the clean start of Play, clear a live pro crossfade. |
| **Custom preset did not publish tape lanes** | **Fixed (IY)** | Loading a preset publishes the 7-band lanes. Signature load still writes the Concert lanes. |
| **Purity and Exclusive boxes could disagree with the engine** | **Fixed (IY)** | Purity’s checkbox and priority flag stay together. The Exclusive box is the request before open, and the live client after open. A failed Exclusive open unchecks the box. |
| **Early kernel quieter than Concert asked** | **Fixed (IY)** | Ceiling is 0.42. Concert’s 0.14 is stored. The three room sliders can raise that early room, up to about 0.41. |
| **Sliders skipped about 0.2 and ignored the arrow keys** | **Fixed (IZ)** | Click the slider, then arrows move one step. The mouse drag does too. Dry/Wet 0.01, Reverb and Wet Output 0.1 dB, crossfade 0.1 s. |
| **Lightning, lead air, and metallic sat at the wrong frequency** | **Fixed (JA)** | Those one-poles use `exp(−2πf/sr)` at 3400 / 7500 / 6000 Hz. Mix amounts stay. Final dither is TPDF. A monitor line shows peak, LUFS, and correlation. |
| **Quiet scrap when switching folders or pressing Play** | **Fixed (JB)** | Folder load and Play from the start hard-zero. A live song change still holds one sample for the join. Enter and Space play or stop the highlighted row. Left and Right change song while the playlist has focus. Up and Down only move the highlight. |
| **No way to let Windows place the audio thread** | **Added (JC)** | CPU Affinity **Off** unpins only the audio callback (full process mask, ideal processor cleared). Exclusive no longer forces that thread onto cores 2–5. The decoder and the window stay split. **Auto** stays the default. Signature / Concert load selects Auto again. |
| **Top and bottom controls fall off a short screen** | **Fixed (JD)** | The window opens fitted to the work area. Resize and maximize keep the 1152:900 picture, so the same controls stay on screen at a smaller or larger size. |
| **Rack too crowded to read** | **Changed (JE)** | Dry/Wet, Reverb Gain, Wet Output, Warmth, Saturation, and the limiter sliders sit on plates opened from the stage name. The checkbox only turns that stage on or off. No Background is a blank black field and it persists. |
| **Empty band under CPU Affinity** | **Changed (JE)** | That space is the loaded file’s waveform, on the same glass as the playlist. Click it to seek. The level meter is a vertical pair under Naught Limiter, on that same glass, down the right side. |
| **Lime text lost on the room** | **Changed (JE)** | Every UI letter has a one-pixel black halo. The fringe disappears on black glass and shows where the photo or the rack wordmark sits behind a letter. |
| **DSD files did not open** | **Added (JF)** | Stereo DSF and uncompressed DFF open as 176.4 kHz PCM through Concert. The billboard says DSD as 176.4 PCM. DST, mono, multichannel, and rates that do not land on 176.4 stay unsupported. |
| **48 kHz-family DSD did not open** | **Added (JK)** | Those rates integer-divide to 192 kHz PCM with the same Kaiser, Sony bit order, and SACD level. The billboard says DSD as 192 PCM. 44.1-family DSD still says DSD as 176.4 PCM. |
| **Treble grain on DSD** | **Fixed (JH)** | The low-pass was flat through 40 kHz, so DSD noise reached Horn, Console, Soft Clip, and tape glue and folded into the treble. The pass is 20 kHz and the stop is 21 kHz. JG's first knee stopped at 30 kHz. Those detents are unchanged. |
| **Playlist order was fixed after load** | **Added (JG)** | Hold a row and drag it. A short click still plays. A drag while a song is playing keeps that song and keeps Exclusive open. |
| **Title bar did not show the release** | **Added (JG)** | The release letter sits after Naught Audio Player, before the credit. |

### Exclusive mode — what users should know

- **ON (default Concert):** best quality / low-latency path to the DAC. **Other apps usually cannot play sound on that device until you switch to Shared or quit NAUGHT.**
- **OFF (Shared):** Windows mixes NAUGHT with browsers, Discord, system sounds, and the rest. Shared opens at 48 kHz, then 44.1 kHz. The file is resampled to that mixer rate. A Shared open that stays Exclusive is closed and is not treated as success.
- **Toggling Exclusive while a track is loaded:** playback **stops** while the device reopens, then auto-resumes from the same position when the new client is live. **Exclusive OFF (Shared)** always resumes after Shared opens. **Exclusive ON** resumes only if Exclusive actually opened — and Play will not run a second exclusive reopen (that was the static path). If Exclusive fails and falls back to Shared, press **Play**. There is a short mute, not a seamless hot-swap.
- **Clicking the next playlist row (HU / HV / HW / HX / HY / HZ / IA / IB / IC / ID / IE / IF / IG / IH / II / IJ / IK / IL):** does **not** reopen Exclusive. The current client stays up; the next file attaches with native match, halfband, or hidden polyphase. Pitch stays correct. Mute **holds the last sample** until the new file is attached, then **one** cosine join. Rapid clicks load the last row you hit. Live click **starts at sample 0** (worker rewind + 2-chunk nose). Fill thread is **pinned off the UI cores**. Wrap-next does **not** TimeSlice-fill the last file in the background (that busy-spun). TimeSlice **always waits ≥5 ms**. The leftover **30 s next-file decoder is off**. Natural album wrap still happens when the last track actually ends; that commit **steals** wrap-next (no rebuild / remute). Empty-player clocks show **`0:00 / 0:00`** on the first frame. To native-match a different file rate, use **Play** or the Exclusive checkbox (those still drain, then reopen). A stereo DSF or uncompressed DFF is already 176.4 or 192 kHz PCM before that attach, so click-next still does not reopen Exclusive. The low-pass protects 20 kHz before Horn, Console, Soft Clip, and tape glue. Holding a row and dragging it also leaves Exclusive open. JH reads each DSF byte least-significant bit first, stops the decimator by 21 kHz, and aligns SACD level by 6 dB. A drag still leaves Exclusive open. **Clear Playlist** empties the list, stops playback, and leaves that same Exclusive client open. **Load Audio** and **Load Folder** add to the list. A song that is already playing keeps playing, and that append does not reopen Exclusive. An empty list still loads the first file and waits for Play. The clock on the right of the seek bar is time left. Find does not open files. A playlist row shows the filename. Choosing any factory voice does not reopen Exclusive. A click still keeps this Exclusive client. Dry at exact unity, a matched rate, and no crossfade passes the file's codes. Any other gain, a resampler, a running crossfade, or the desk, still dithers. The strip reads Dry · bit perfect on that path for every device word. The crossfade checkbox can turn the album blend off.

### Restore points (recent)

| Path | Contents |
|------|----------|
| `_restore_points/ship_HF_clean_audio_*` | Clean exclusive audio (pre-UI polish) |
| `_restore_points/ship_HJ_ui_exclusive_*` | Quit release + fixed window + multiband bg |
| `_restore_points/pre_polyphase_src_20260816_225425` | **Before** hidden polyphase SRC (native / halfband / JUCE resample still ship) |
| `_restore_points/pre_playlist_display_v310HR_20261019_115041` | **Before** HS/HT playlist ellipsis, Unicode billboard, and hover tooltips |
| `_restore_points/pre_freeze_harden_v310HT_20261114_190902` | **Before** HU click-next Exclusive hang harden |
| `_restore_points/pre_pole_fidelity_v310IZ_20261115_143914` | **Before** JA pole honesty, dither, and the monitor line |
| `_restore_points/pre_playlist_keys_v310JA_20261115_152922` | **Before** JB playlist keys and the quiet folder / Play edges |
| `_restore_points/pre_window_scale_v310JC_20261129_214926` | **Before** JD uniform window scale |
| `_restore_points/pre_plates_masters_v310JD_20261205_211024` | **Before** JE plates, two masters, No Background, and playlist drop |
| Current tree | **KY** = Lead's five gains are integer IEEE binary32, then one Q30 convert. Open, engage, and wet ramps, the seat and tape exp, one-pole design, the width and reverb ticks, makeup, and the dither add are fixed point. The JUCE store stays the handoff. Gardner's FFT stays float on that tail. Concert numbers and the kernel dry law stay. The title bar shows v3.10.KY. Concert boot log `v3.10.KY`. **KX** = Distance, the tape envelope, console and lane drive, and the room mix are Q30. The seat at 0.00 still does not write the bus. Lead's five gain lines, the sin and cos open ramps, one exp per block for the seat and for tape attack and release, one-pole and Kaiser design, the width LFO phase, the reverb smoother, and the JUCE store stay float. Concert numbers and the kernel dry law stay. The title bar shows v3.10.KX. Concert boot log `v3.10.KX`. **KW** = Gardner's room tail is a block-float FFT. The nose, the partitions, and the mix onto the bus are Q30. The tail stays int64 until that mix. Full-scale noise through a 0.28 impulse differed from the float tail by 19.297 codes at the worst sample and 4.152 rms, and it was closer to a double convolution than the float tail. A 768-part block of 2048 samples finished in 13.33 ms. From 88.2 kHz up the room is still the FDN. Concert numbers, Distance, and the kernel dry law stay. The title bar shows v3.10.KW. Concert boot log `v3.10.KW`. **KV** = The Kaiser sample multiply, the horn duck, the lead energy, the tape and horn mix, and a compression-on tape law are Q30. Dither noise is an integer triangle and the add stays at the device step. Lead gains stay within 4 Q30 counts of the old float energy. The tape law's worst point in the player was 0.00108 dB, and Concert compression stays off. Gardner's FFT stays float. Concert numbers, Distance, and the kernel dry law stay. The title bar shows v3.10.KV. Concert boot log `v3.10.KV`. **KU** = Exact 2:1 halfband multiply is Q30. Float stays at the buffer edge. The fold stays within one 24-bit code of the float multiply. Kaiser stays a double accumulator. Gardner's FFT stays float. The two spare kernel copies are gone. Concert numbers, Distance, and the kernel dry law stay. The title bar shows v3.10.KU. Concert boot log `v3.10.KU`. **KT** = Kernel plate Distance. 0.00 is today's Concert seat and does not touch the bus. Off that detent the direct falls, the room waits up to 12 ms, and a high shelf takes up to about 3 dB off the direct. Dome sits at 0.25, Hall at 0.40, and Far at 0.75. Their room scales return to the Concert hall. Analog and Digital stay. The kernel dry law stays. The title bar shows v3.10.KT. Concert boot log `v3.10.KT`. **KS** = High-rate FDN keeps the direct signal and leaves the width target at 1.24. Gardner starts at tap 32, where the kernel stops. The limiter hears the new sample and plays the one from 64 samples ago. Air and void-zero stay on their 48 kHz corners. The kernel dry law stays. Distance stays off the kernel plate. The title bar shows v3.10.KS. Concert boot log `v3.10.KS`. **KR** = Shared recovery stays on 48 kHz then 44.1 kHz and does not call the default-device open when Exclusive is off. A stopped callback does not write channel 1 on a mono device. A cue click prefills at the cue. Dry restore keeps Diode, Crest, FET, and Sag. A user preset keeps Purity Mode and the saved kernel early mix. Cue INDEX accepts 0 and 1. A busy Remaster start unlocks the row, and a cancel during the final move stays a cancel. Concert numbers stay. The title bar shows v3.10.KR. Concert boot log `v3.10.KR`. **KQ** = At 88.2 kHz and above the readahead ring keeps 5.0 seconds, through 192 kHz. Below 88.2 kHz it stays 2.0 seconds. A seek wipes that ring and returns. DSD decimation stays on the readahead thread. **KP** = Unchecking Exclusive opens Shared at 48 kHz, then 44.1 kHz, so other programs play. A Shared open that stays Exclusive is closed. Exclusive still follows the file rate. **KO** = An m3u keeps each cue's start and end, so that cue returns on its own row. The skin menu says Luxury Lime. The saved key stays warm. A restored playlist keeps its row count, so the clocks and the duration move. The sharper voice is named Naught Signature Digital. Naught Digital still loads that voice. **KN** = A remaster keeps the plates shut. The file is the desk that is already on. A cue advances when it ends. An empty cue name is read back from the sheet in that folder. **KM** = Play after a finished cue, or Play in the last second of that cue, starts that cue again. A plain file in its last second still starts at the beginning. A short cue advances at its end. After a cue remaster, the row moves on. A shared remaster does not write the click blend. A file credit does not replace a cue-sheet name. **KL** = Sort while Remaster is opening the track keeps that file and that cue. Stop unlocks the row before the writer finishes the copy, and that copy does not replace the WAV you chose. Quit releases a next track that is already playing, and it cancels a remaster that has not published. An Exclusive handoff into a cue fills that cue before the join. **KK** = Remaster stays locked through the tape plate. Sort during the open follows the remaster row and the snapped cue. Stop during the re-read does not replace the chosen WAV, and a failed replace cannot delete it. Stop at a gapless join does not start the next song. A shared gap is not written into a passing remaster. A cue boundary opens off the window thread. A file that hands off into a cue starts at that cue. Right-click Play and Remove follow the span. **KJ** = Remaster locks the row and the desk until the billboard reaches 100%. Stop is the only cancel. The WAV is that live pass, and playing it here runs the desk again. The playlist has no song ceiling. One button names the next sort. At rest it reads Sort Artist, and each press applies that sort and moves the label on. The playing song stays put. A drive root such as C:\ can be watched. Windows, Program Files, AppData, and the other system folders are left out. The list column is a little wider and a little taller. Dry at exact unity, a matched rate, and no crossfade passes the file's codes. Dither stays on for any other gain, a resampler, a running crossfade, or the desk. The strip reads Dry · bit perfect on that path for every device word. The crossfade box starts checked at 0.3 s. Unchecked, the album is gapless and the billboard says Gapless. Checked, the billboard says Crossfade: ON. The folder path is a box above the playlist. Type a path and press Enter to watch that folder. Load Audio, Load Folder, and a drop add songs and leave that box alone. The box under it shows the current song. Click it to watch that song's folder. Empty the watch box to stop watching. That watch does not start playback. A .cue becomes one row per track. The song list uses the full column. Remaster sits above Remove and Clear and writes a 24-bit WAV of the live callback, including a loaded IR and every enabled stage. The WAV comment is Remastered with Naught Audio Player Created by Timothy Hart Branton JR. The strip under Prev and Next names the live path with a middle dot. Gardner or FDN is named only while that tail is in the samples, and neither is named when no IR is loaded. SRC is named only while a resampler is running. Soft-clip OS is named only while those stages are in the samples, and the selected depth stays live during a resampler. A late callback still sheds it. Dry reads Dry · plain when the rates match. Output stays PCM. Sixty-five factory voices. The skin label is Concert Hall Yellow. Concert numbers stay. The title bar shows v3.10.KQ. Concert boot log `v3.10.KQ`. |

### This session — Plans A–C (HO → HR + Plan C) then HS/HT (playlist + tips) then HU/HV/HW (click-next hang + join)

| Pass | What shipped |
|------|----------------|
| **HO** | Billboard ASCII sanitize (filenames / unsupported / quit). Exclusive **OFF** auto-resumes on Shared. Parked T2 dropped on mode switch. |
| **HP** | Exclusive **ON** auto-resumes only if Exclusive actually opened. One-shot `PLAY NATIVE PATH SKIP` so resume cannot close the client we just built. Timer and a manual Play cannot both fire. |
| **HQ (Plan A)** | Billboard and MMCSS follow the **live** device (not toggle intent). Buffering log is `src=native\|halfband\|polyphase`. Volume slider updates **both** transports. Dry/kernel/tape/bypass published as atomics (callback does not read `ToggleButton`). |
| **HR (Plan B)** | Dry lane skips the ±1.2 pre-clamp. Full Fixed-Point toggle **hidden** (it never drove the live Q30 bus). Dry Mode **locks** stacked **toggles, sliders, knobs, upsample, and presets**: touch one and Dry turns off, snapshot restores, then the new value is kept. **Naught Kernel** moved into the old Fixed-Point slot (next to Multi-Band Tape). Concert boot log is `v3.10.HR`. |
| **HS** | Playlist long names **ellipsis** (14 pt, no shrink-to-fit). Hover a truncated row for the **full filename**. Billboard **keeps Unicode** letters; em-dash / curly quotes still flatten (HO). `TooltipWindow` so hover tips actually appear. Concert boot log `v3.10.HS`. Restore: `_restore_points/pre_playlist_display_v310HR_20261019_115041`. |
| **HT** | Hover tooltips on the rest of the rack (Load / Play / mix / Exclusive / buffer / upsample / character toggles / limiter knobs / presets / Multi-Band Tape panel). Same plain language as this Controls guide. Concert boot log `v3.10.HT`. |
| **HU** | Click-next hang: live playlist click **keeps** the Exclusive client (no `closeAudioDevice`); finite mute; no Concert DSP on the UI thread; no `Slider::getValue` on the audio callback. Natural pro-xfade unchanged. Concert boot log `v3.10.HU`. Restore: `_restore_points/pre_freeze_harden_v310HT_20261114_190902`. |
| **HV** | Click-next **pop** + last-track hang: mute stays through attach/start (was cleared mid-load); skip wrap `createReaderFor` of the first file; FDN/kernel clear on the muted callback; hold-join kept; ~5 ms raised-cosine unmute. Concert boot log `v3.10.HV`. |
| **HW** | Last-row freeze + remaining pop: suppress wrap xfade ~3 s after click (stale pos/len vs shorter last file); require playhead actually in this file; mute holds last sample; cosine join after DSP; no FDN slam on click mute; skip decoder-pump I/O on live click. Concert boot log `v3.10.HW`. Natural album xfade unchanged after the window. |
| **HX** | Last-row **Not Responding** on fast click-through: Exclusive CB took `callbackLock` via `isPlaying`/`getCurrentPosition` **before** mute, deadlocking UI `stop`/`setSource`. Mute/hold is now first in the CB. Click mute is a latch. Rapid clicks coalesce to the latest row. **One** hold-join after load (HW remute-4 was the double pop). Concert boot log `v3.10.HX`. |
| **HY** | Rapid-click **Not Responding on any row**: live click no longer runs VoidBuffering’s 0.75 s / 8000-spin prefill on the UI thread (that matched “slower clicks freeze less”). Light prefill 1–2 chunks; readahead thread fills the rest. Concert boot log `v3.10.HY`. |
| **HZ** | Last-row **Not Responding**: live Exclusive click `createReaderFor` + old VoidBuffering destructor no longer run on the UI thread. Wrap xfade to track 0 stays off until this file’s playhead has been seen near 0. Concert boot log `v3.10.HZ`. |
| **IA** | Last-row freeze: Exclusive xfade prep of the last file no longer does a 0.75 s UI prefill; clicking last **steals** that prepped transport instead of opening the file twice. Concert boot log `v3.10.IA`. |
| **IB** | IA last-row regression: steal ran **stop / `prepareToPlay` on the UI thread before `start()`**, so the selected-row paint never finished and the last track did not play. IB **starts then paints then unmutes**; skip UI prefill; steal does not wipe the ring. Concert boot log `v3.10.IB`. |
| **IC** | IB last-row still Not-Responding after paint+play: steal `setSource(nullptr)` tore down the last file on the UI thread; wrap opened track 0 on the message thread. Pin stolen buffer; skip ring wipe at 0; wrap `createReaderFor` off-UI. Concert boot log `v3.10.IC`. |
| **ID** | IC last-row still Not-Responding after paint+play: readahead **highest** on UI cores spun a 5 s last-file fill. Yield 1 chunk / 15 ms for 4 s after a live click; live `setSource` and wrap attach off-UI. Concert boot log `v3.10.ID`. |
| **IE** | ID last-row hang + selection paint stuck on the previous row: worker `setSource` skipped `selectRow`. Paint on click; live `setSource` on UI after 40 ms; readahead **normal** for 4 s. Concert boot log `v3.10.IE`. |
| **IF** | IE last-row still froze after paint+play: UI `setSource` waited TimeSlice. Worker `setSource`; wrap try_lock; readahead **high** not TIME_CRITICAL; empty `0:00 / 0:00` on first frame, Exclusive open after paint. Concert boot log `v3.10.IF`. |
| **IG** | IF last-row still froze after paint+play: wrap last-file fill busy-spun TimeSlice (`return 0`) on UI cores. Yield decodes nothing; hungry fill waits 5 ms. Concert boot log `v3.10.IG`. |
| **IH** | IG 0-chunk yield + underrun skip made clicks start into the file; last 96k 24-bit FLAC still froze. Worker rewind-to-0 + 2-chunk nose; hold playhead on underrun; wrap first decode on worker; readahead normal/below-normal; 1 chunk/slice. Concert boot log `v3.10.IH`. |
| **II** | IH last-row still froze after paint+play; **seconds counter stuck** (message pump dead). Live `SetThreadAffinityMask` on TimeSlice (JUCE mask after start never applied); Exclusive fill 6–7, UI 0–1, audio 2–5; pump on fill cores + clock atomic. All playback types. Concert boot log `v3.10.II`. |
| **IJ** | II last-row still froze. Legacy playlist decoder **re-read 30 s of the next file** (last row when on second-to-last). Xfade commit `stop`/`setSource`/full prefill/`createReaderFor` on the UI. Thread not started on ship pro-xfade; commit off-UI + light prefill. Concert boot log `v3.10.IJ`. |
| **IK** | IJ last-row still **spun** into Not-Responding. JUCE TimeSliceThread `timeToWait=0` with two clients (live + wrap last). Park wrap-next; kick fill on the live transport only; TimeSlice waits ≥5 ms. Concert boot log `v3.10.IK`. |
| **IL** | IK last-row freeze gone; last→0 wrap **double-popped**. Blend-complete wet slam + commit rebuild/seek/200 ms remute-from-zero. Steal wrap-next (pin playhead); one hold-join; one wet open. Concert boot log `v3.10.IL`. |
| **IM** | Title bar **Naught Audio Player  ·  Created by Timothy Hart Branton JR**. All function labels **16 pt bold**. Concert boot log `v3.10.IM`. |
| **IN** | IM 16 pt was still shrinking/clipping long names (Exclusive **low la...**; Limiter in 100 px). No shrink; parentheticals on hover; wider Multi-Band / Limiter boxes. Concert boot log `v3.10.IN`. |
| **IO** | IN Dry / Limiter / knobs overlapped center labels. Strip back to the right edge; Dry aligned with limiter; slider values stop before the strip. Concert boot log `v3.10.IO`. |
| **IP** | IO clipped **Naught Limi...**. Pinch 55 px left of IO (15 px right of IN). Concert boot log `v3.10.IP`. |
| **IQ** | Limiter knob readouts centred under Threshold / Ceiling / Release. Concert boot log `v3.10.IQ`. |
| **IR** | Wet Output rack label **Wet Output (dB)** (was clipped **Gain (d...**). Concert boot log `v3.10.IR`. |
| **IS** | Bad load/click no longer claims ready. One slider readout. Limiter knobs match live floors. Tape panel documented as stored. Concert boot log `v3.10.IS`. |
| **IT** | Dry stacked toggles and Saturation keep the click after the snapshot restore. Concert boot log `v3.10.IT`. |
| **IU** | Seek while Exclusive or playing does not call transport length/position on the UI thread. Concert boot log `v3.10.IU`. |
| **IV** | 7-band tape panel drives the live split. Warmth glue stays. Concert boot log `v3.10.IV`. |
| **IX** | Dry/Wet, Reverb Gain, and Wet Output scale the live kernel and Gardner tail. Concert positions stay the current hall. Concert boot log `v3.10.IX`. |
| **IY** | Stop clears a live crossfade. Custom presets publish the 7-band lanes. Purity and Exclusive boxes match live state. Kernel wet ceiling 0.42 so Concert 0.14 is stored. Concert boot log `v3.10.IY`. |
| **IZ** | Mix, warmth, crossfade, limiter, and tape-lane sliders take keyboard focus. Arrow keys and the mouse move one interval. Seek bar stays click-to-jump. Concert boot log `v3.10.IZ`. |
| **JA** | Lightning 3400 Hz, lead air 7500 Hz, and metallic 6000 Hz use `exp(−2πf/sr)`. Amounts stay. TPDF dither on the final word. Monitor line shows peak, LUFS, and correlation. Concert boot log `v3.10.JA`. |
| **JB** | Enter and Space play or stop the highlighted playlist row. Left and Right change song while the playlist has focus. Up and Down only move the highlight. Folder switch and Play from the start hard-zero. Metallic tame stays 0.13. Concert boot log `v3.10.JB`. |
| **JC** | CPU Affinity combo **Off** (id 6). The audio callback uses the full process mask and clears its ideal processor. Exclusive does not force that thread onto cores 2–5. Decoder and window stay split around Exclusive cores 2–5 (8-core: decoder 6–7, window 0–1) or around the Shared Auto mask. Pro Audio / MMCSS stay. Auto (id 1) stays the default. Signature / Concert preset load still selects Auto. Off is stored in a saved preset, not as its own boot setting. Dry does not lock affinity. Concert DSP unchanged. Concert boot log `v3.10.JC`. |
| **JD** | The window opens fitted to the monitor and can be resized or maximized. The picture stays 1152:900, so a short screen and a 2K screen show the same layout. The design surface is not laid out again on each size message. Concert DSP unchanged. Concert boot log `v3.10.JD`. |
| **JE** | No Background persists. Drop appends and leaves playback up. A stage name opens one plate; the checkbox only turns that stage on or off. Master Wet and Master Dry. Transport gain stays 1. Prev and Next under the playlist. The waveform fills the space above the seek bar, on the playlist glass. The level meter stands under Naught Limiter, on that same glass. UI letters have a one-pixel black halo. Concert detents unchanged. Concert boot log `v3.10.JE`. |
| **JF** | Stereo DSF and uncompressed DFF open as 176.4 kHz PCM through Concert. The low-pass runs on the readahead thread. The billboard says DSD as 176.4 PCM. Not bit-perfect. DST, mono, multichannel, and non-176.4 rates do not open. Load IR stays PCM. Concert detents unchanged. Concert boot log `v3.10.JF`. |
| **JG** | The DSD low-pass protects 20 kHz and is about 110 dB down by 30 kHz. Horn, Console, Soft Clip, and tape glue keep their Concert numbers. Hold a playlist row and drag it. A short click still plays. The title bar shows the release after Naught Audio Player. Concert boot log `v3.10.JG`. |
| **JH** | DSF bytes are read least-significant bit first. The decimator is flat through 20 kHz and about 110 dB down by 21 kHz. SACD level is aligned by 6 dB. A scrollbar drag does not reorder. The view stays on the drop. A drag does not cut a crossfade that is already ending. Concert numbers stay. Concert boot log `v3.10.JH`. |
| **KY** | Lead's five gains are integer IEEE binary32, then one Q30 convert. Open, engage, and wet ramps, the seat and tape exp, one-pole design, the width and reverb ticks, makeup, and the dither add are fixed point. The JUCE store stays the handoff. Concert numbers and the kernel dry law stay. Concert boot log `v3.10.KY`. |
| **KX** | Distance, the tape envelope, console and lane drive, and the room mix are Q30. The seat at 0.00 still does not write the bus. Lead's five gain lines stay the float32 formula. One-pole design, the open ramps, and the JUCE store stay float. Concert numbers and the kernel dry law stay. Concert boot log `v3.10.KX`. |
| **KW** | Gardner's room tail is a block-float FFT. The nose, the partitions, and the mix onto the bus are Q30. The tail stays int64 until that mix. Full-scale noise differed from the float tail by 19.297 codes at the worst sample. A 768-part block of 2048 samples finished in 13.33 ms. From 88.2 kHz up the room is still the FDN. Concert numbers, Distance, and the kernel dry law stay. Concert boot log `v3.10.KW`. |
| **KV** | Kaiser sample multiply, horn duck, lead energy, and tape and horn mix are Q30. Dither noise is an integer triangle. A lane compressor uses a Q30 log and power while compression is on. Lead gains stay within 4 Q30 counts. The player sweep stayed within 0.00108 dB. Concert compression stays off. Gardner's FFT stays float. Concert numbers, Distance, and the kernel dry law stay. Concert boot log `v3.10.KV`. |
| **KU** | Exact 2:1 halfband multiply is Q30. Float stays at the buffer edge. The fold stays within one 24-bit code of the float multiply. Kaiser stays a double accumulator. Gardner's FFT stays float. Concert numbers, Distance, and the kernel dry law stay. Concert boot log `v3.10.KU`. |
| **KT** | Kernel plate Distance. 0.00 is today's Concert seat and does not touch the bus. Off that detent the direct falls about 6 dB across the travel, the room waits up to 12 ms, and a high shelf takes up to about 3 dB off the direct. Dome is 0.25, Hall is 0.40, and Far is 0.75. Those three return to the Concert room scales. Analog, Digital, and the other 62 voices stay at 0.00. The kernel dry law stays. Concert boot log `v3.10.KT`. |
| **KS** | High-rate FDN keeps the direct signal. The late send stays 0.1344. The width target stays 1.24. Gardner starts at tap 32. The limiter hears the new sample and plays the delayed one. Air and void-zero stay on their 48 kHz corners. The kernel dry law stays. Distance stays off the kernel plate. Concert boot log `v3.10.KS`. |
| **KR** | Shared recovery stays on 48 kHz, then 44.1 kHz, and does not call the default-device open when Exclusive is off. A stopped callback does not write channel 1 on a mono device. A cue click prefills at the cue. Dry restore keeps saturation ids 4–7. A user preset saves Purity and the saved kernel early mix. Cue INDEX accepts 0 and 1. A busy Remaster start unlocks the row, and a cancel during the final move stays a cancel. Concert numbers stay. Concert boot log `v3.10.KR`. |
| **KQ** | At 88.2 kHz and above the readahead ring keeps 5.0 seconds, including 176.4 and 192 kHz. Below 88.2 kHz it stays 2.0 seconds. 48 kHz is exactly 2.0 seconds. 44.1 kHz sits on the 96,000-sample floor, about 2.18 seconds. A seek wipes the ring and returns. DSD decimation stays on the readahead thread. The audio thread copies float PCM into the Q30 desk. Concert numbers stay. Concert boot log `v3.10.KQ`. |
| **KP** | Unchecking Exclusive opens Shared at 48 kHz, then 44.1 kHz, so other programs play. The file is resampled to that mixer rate. A Shared open that stays Exclusive is closed. A failed Shared open does not reopen Exclusive. Exclusive still follows the file rate. Concert numbers stay. Concert boot log `v3.10.KP`. |
| **KO** | An m3u keeps each cue's start and end, so that cue returns on its own row. A file with no cue comment still arrives as one row. The skin menu says Luxury Lime. The saved key stays warm. A restored playlist keeps its row count, so the clocks and the duration move. The sharper voice is named Naught Signature Digital. Naught Digital still loads that voice. Concert numbers stay. Concert boot log `v3.10.KO`. |
| **KN** | A remaster keeps the plates shut. The file is the desk that is already on. A cue advances when it ends. An empty cue name is read back from the sheet in that folder. Concert numbers stay. Concert boot log `v3.10.KN`. |
| **KM** | Play after a finished cue, or Play in the last second of that cue, starts that cue again. A plain file in its last second still starts at the beginning. A short cue advances at its end. After a cue remaster, the row moves on. A shared remaster does not write the click blend. A file credit does not replace a cue-sheet name. Concert numbers stay. Concert boot log `v3.10.KM`. |
| **KL** | Sort while Remaster is opening the track keeps that file and that cue. Stop unlocks the row before the writer finishes the copy, and that copy does not replace the WAV you chose. Quit releases a next track that is already playing, and it cancels a remaster that has not published. An Exclusive handoff into a cue fills that cue before the join. Concert numbers stay. Concert boot log `v3.10.KL`. |
| **KK** | Remaster stays locked through the tape plate. Sort during the open follows the remaster row and the snapped cue. Stop during the re-read does not replace the chosen WAV, and a failed replace cannot delete it. Stop at a gapless join does not start the next song. A shared gap is not written into a passing remaster. A cue boundary opens off the window thread. A file that hands off into a cue starts at that cue. Right-click Play and Remove follow the span. Concert numbers stay. Concert boot log `v3.10.KK`. |
| **KJ** | Remaster locks the highlighted row and the desk until the billboard reaches 100%. Stop is the only cancel. The WAV is that live pass, including the desk and that pass's dither. Playing that WAV here runs the desk again. A cue album stops at the last row. A file with no cue still wraps to the first row. Concert numbers stay. Concert boot log `v3.10.KJ`. |
| **KI** | The playlist has no song ceiling. One button names the next sort. At rest it reads Sort Artist, and each press applies that sort and moves the label on. The playing song stays put. A drive root such as C:\ can be watched. Windows, Program Files, AppData, and the other system folders are left out. The list column is a little wider and a little taller. A cue row starts at that track. Concert numbers stay. Concert boot log `v3.10.KI`. |
| **KH** | A .cue becomes one row per track. Type a folder path and press Enter to watch it. The box under that shows the current song path, and a click watches that folder. Load Audio, Load Folder, and a drop add songs and leave the watch alone. Empty the watch box to stop watching. The songs stay. Remove deletes the selected track. Clear Playlist empties the list and the watch. Concert numbers stay. Concert boot log `v3.10.KH`. |
| **KG** | Dry at exact unity and a matched rate passes the file's codes. Dither stays on for any other gain, a resampler, a running crossfade, or the desk. The strip reads Dry · bit perfect on that path for every device word. The crossfade checkbox can turn the album blend off. Concert numbers stay. Concert boot log `v3.10.KG`. |
| **KF** | The folder path is one row above the playlist. Click it to add an album. That append does not start playback. The song list uses the full column. m3u In and Out append songs and do not start them. Find, the caret, and menu highlight follow the skin. A shared stem shows its extension. The stored rate paints on the row. A click on the L/R meter clears the peak hold. The strip under Prev and Next names the live path with a middle dot. Gardner or FDN is named only while that tail is in the samples, and neither is named when no IR is loaded. SRC is named only while a resampler is running. Soft-clip OS is named only while those stages are in the samples, and the selected depth stays live during a resampler. A late callback still sheds it. Remaster sits above Remove and Clear and writes a 24-bit WAV of the live callback, including a loaded IR and every enabled stage. The WAV comment is Remastered by Naught Audio Player created by Timothy Hart Branton JR. Dry reads Dry · plain when the rates match. Output stays PCM. The skin label is Concert Hall Yellow. Concert numbers stay. Concert boot log `v3.10.KF`. |
| **KE** | Twenty-four voices fill the last empty seats. Sixty-five factory voices. Concert Hall wears signal yellow. The hall picture hangs a classic vertical line array. Concert numbers stay. Concert boot log `v3.10.KE`. |
| **KD** | Concert Hall is a fourth skin, champagne gold, luxury plates. The desk skin is labeled Control Room Amber. Luxury Warm stays the default. Concert numbers stay. Concert boot log `v3.10.KD`. |
| **KC** | Control Room keeps the luxury plates and wears a hot amber accent. Luxury Warm stays lime. CosmoNaught Cyan stays cyan. Concert numbers stay. Concert boot log `v3.10.KC`. |
| **KB** | Choosing Control Room paints that room. Remove and Clear Playlist follow the skin colour, so CosmoNaught Cyan writes those two in cyan. Control Room keeps the Luxury Warm plates and the lime theme. Concert numbers stay. Concert boot log `v3.10.KB`. |
| **KA** | Control Room is a third skin. Luxury Warm stays the default. Control Room stays on the next launch. CosmoNaught Cyan stays this session only. Look only. Concert numbers stay. Concert boot log `v3.10.KA`. |
| **JZ** | Eight voices join the thirty-three: Wool, Pinch, Haze, Floor, Arc, Glint, Anchor, and Keel. No new curve. Concert numbers stay. Concert boot log `v3.10.JZ`. |
| **JY** | Soft Clip adds Sag. Sixteen voices join the seventeen: Swell, Shelf, Weight, Punch, Bus, Coil, Grain, Bottle, Broadcast, Desk, Fat, Oxide, Triode, Firm, Receiver, and Glow. Concert numbers stay. Concert boot log `v3.10.JY`. |
| **JX** | Soft Clip adds Diode, Crest, and FET. Tape and Tube stay. Seven voices join the ten: Glue, Valve, Round, Chest, Edge, Dome, and Press. Concert numbers stay. Concert boot log `v3.10.JX`. |
| **JW** | A playlist row shows the filename. The stored credit stays for Find. Paint, hover, and a click do not open the file. Concert numbers stay. Concert boot log `v3.10.JW`. |
| **JV** | The right clock is time left. Find matches title, artist, and filename, and a miss while playing leaves the billboard. Rows show stored Title - Artist. Each factory voice shows one sentence, then a song returns the billboard to Title - Artist. Concert numbers stay. Concert boot log `v3.10.JV`. |
| **JR** | The player opens on the last factory voice you chose. An empty voice attribute still opens on Naught Signature Analog. Concert numbers stay. Concert boot log `v3.10.JR`. |
| **JQ** | The Concert voice is named Naught Signature Analog. Naught Digital stays the sharper voice. The plates are unchanged. Ten voices. Concert boot log `v3.10.JQ`. |
| **JP** | Ten factory voices. Naught Far, Slam, Veil, Spark, and Voice use the tape drive, the in-band rolloff, and the far room the first five do not. Concert numbers stay. Concert boot log `v3.10.JP`. |
| **JO** | Five factory voices. Naught Signature Sound stays Concert. Naught Digital, Close, Hall, and Warm set the live plates. Deep Naught is retired. Buffer, Exclusive, upsample, and the two masters stay put. Concert numbers stay. Concert boot log `v3.10.JO`. |
| **JN** | The playlist, the last folder, and the two masters come back, on the row you left, at that playhead. Press Play. That restore does not start the song. Startup still opens Exclusive the same way an empty window does, and Stop stores that playhead. A restored file that is not on disk is counted, and that line stays up. If the next file in a playing album will not open, that one row is skipped, Exclusive stays open, and the status names the file. Title - Artist also reads WAV, AIFF, M4A, OGG, Opus, and WMA. Find highlights a filename in the loaded list and does not start it. A second launch raises the open window. Concert numbers stay. Concert boot log `v3.10.JN`. |
| **JM** | Remove sits beside Clear Playlist and drops the highlighted row. Right-click a row for Play, Remove, or Show in Explorer. The right-click does not start the row. While a file is playing, the billboard shows Title - Artist when those tags exist, otherwise the filename. Delete and Backspace still remove one row. No key clears the list. Concert numbers stay. Concert boot log `v3.10.JM`. |
| **JL** | The playlist, the last folder, and Master Wet and Master Dry come back. Press Play. That restore does not start the song. Delete or Backspace removes the highlighted row and does not start the next one. A folder with songs plus album subfolders also picks up one level of those subfolders. An empty folder still walks the tree. A refused DSD file says mono, multichannel, DST, or a rate that lands on neither 176.4 nor 192. The tape plate title closes that plate. Load IR refuses DSD. Concert numbers stay. Concert boot log `v3.10.JL`. |
| **JK** | 48 kHz-family stereo DSF and uncompressed DFF open as 192 kHz PCM. Same two-stage Kaiser, 20 kHz pass, 21 kHz stop, Sony DSF order, and SACD ×2 as the 176.4 path. 44.1-family DSD still lands at 176.4. Billboard names the landing. The pointer turns into a hand on Naught Horn, Naught Console, Naught Kernel, Naught Limiter, Naught Multi-Band Tape, and Soft Clip Dry. Those names open the plates. Concert numbers stay. Concert boot log `v3.10.JK`. |
| **JJ** | Load Audio and Load Folder add to the list. A playing song keeps playing, and Exclusive stays open. An empty list still loads the first file and waits for Play. The same folder twice appends a second copy. Clear Playlist is how you empty the list. Concert numbers stay. Concert boot log `v3.10.JJ`. |
| **JI** | Clear Playlist sits above the list. It empties the list, stops playback, blanks the clocks and the waveform, and leaves Exclusive open. Play then asks for a file. An in-flight click or folder scan cannot put the list back. A load during the detach keeps its file. A finishing crossfade cannot paint a cleared list. Concert numbers stay. Concert boot log `v3.10.JI`. |
| **Plan C** | Hidden SRC emit uses **256-phase Kaiser tables** (lerp) instead of per-sample `sinc`. **128 taps / β=11** / cutoff 0.88 (was 80 / β=9). EOF pad actually sees end-of-file. Offline proof: `tests/void_polyphase_src_test.exe`. Native match and exact 2:1 halfband unchanged. |
| **Gardner IR tail** | `kUseGardnerIrTail = true`. Kernel nose (32 RT / 128 store). Loaded IR: uniformly partitioned conv (time-domain first partition zeroed; FFT overlap-save tail, cap 196608 taps). **Exclusive 44.1/48k and Shared** run the tail (44.1 Exclusive soak: 768 parts, `lastCbMs` 3–8). **Exclusive ≥88.2 kHz** keeps the 8-line FDN (96k Exclusive + 768 parts measured `lastCbMs` 28 &gt; ~21 ms quantum). Numeric: `tests/void_gardner_test.exe`. Restore: `_restore_points/pre_gardner_ir_20260817_150000`. |
| **Arithmetic suite** | `tests/void_arithmetic_test.exe` **ALL PASS** — Q30 convert/mul/sat/softclip, halfband 2:1, Dry pre-clamp skip, VoidKernel impulse/determinism. |

Live Exclusive 44.1 on/off soaks: native match when Exclusive holds 44.1; `src=polyphase` only on Shared 48k + 44.1 file; `PLAY NATIVE PATH SKIP` + `autoResume=T` on Exclusive ON resume. Volume, seek, Exclusive, buffer, affinity, Purity, skin, and crossfade length are **not** Dry-locked (Dry never owned them).

---

## Engineering discipline — laboratory instrument, avionics clock, telemetry mind

Outside observers have described the desktop engine as closer to **mission-critical software** than to a typical media player — the same family of thinking you find in laboratory instruments, aerospace avionics, and telemetry processing. That is **not** a certification plaque (no DO-178 / lab-cal claim). It is a statement about *how the machine is allowed to fail* — and that the path is **deterministic** when the gates are honest.

**Determinism, here, is not a slogan.** It means the same file, same settings, same Exclusive client, same device rate, should produce the same arithmetic through the Signature stack — not a slightly different float rounding each soak because the mixer, the scheduler, or a hidden resample changed its mind.

- **Fixed-point (Q30 wide accumulate)** keeps quantization a known, uniform property of the word size, not signal-dependent grain that wanders with level.
- **WASAPI Exclusive** owns the endpoint so Windows cannot rewrite the stream.
- **Native rate** when the DAC allows means no halfband “help.”
- The **audio callback** does not allocate, decode, or wait on a lock; IR refill and next-track prep live on other threads behind lock-free rings (Michael & Scott–class).
- **MMCSS / affinity** keep the callback a scheduled instrument, not a guest of the desktop.
- **Oryaaaa-style** cache-aware writes, prefetch, and memory hygiene treat silicon as part of the signal path.

A lab instrument does not “feel” a sample and hope. It measures, accumulates in known arithmetic, and keeps the noise floor a property of the design. Avionics does not do surprise work on the deadline. Telemetry does not throw away the clock: rate match, Exclusive, fences — jitter stays a specification instead of a mood.

Naught was built on those reflexes. Early energy is a **short Q30 FIR** (VoidKernel, first 32 taps) so the room still answers at sample zero. A loaded IR uses **Gardner-family partitioned convolution** on Exclusive **44.1/48 kHz** and **Shared**; Exclusive **88.2 kHz and up** keeps the **FDN** so the 96 kHz Exclusive quantum is not blown. Consumer players optimize for convenience. Mission-critical stacks optimize for **bounded, deterministic behavior under load**.

| Lane | What “deterministic” means |
|------|----------------------------|
| **Signature ON** | Deterministic *processing* — the same color, the same space, every time. |
| **Dry Mode + Exclusive + rate match + unity (~0 dB)** | The transparent lane (decoder passthrough; not a lab hash of file bits). |

Not because a song is a flight computer — because the silence between notes deserves the same respect a sensor channel gets when the reading has to be true.

This lore also lives on the site: [naughtaudio.com](https://naughtaudio.com) → Research.

---

## Dry ↔ Wet — the argument the machine was built to provoke

That step from Dry to Wet is where Naught makes its case. Dry is not a disclaimer. Wet is not an apology. Together they shift the conversation off the analyzer plot and onto how hearing actually works — a room, a body, a pair of ears, not a flat file on a grid.

**Dry** is the integrity test. Exclusive, rate-matched, unity, Signature off: decoder passthrough. It proves the engine is not a sloppy color box that only sounds “good” because it is broken. A professional can measure the clean lane and see a serious player — then stop blaming the software and start listening to the recording. That baseline is the permission slip for everything that follows.

**Wet** is the calculated one. Tape glue, console and horn, kernel early energy, limiter as a ceiling, measured IR and late diffusion — not accidental hash. The stack is a deliberate attempt to put back the physical behavior digital distribution strips out: sound in a space, energy that has already met walls and air, presence that feels like listening in a room rather than inside a silent file. Headphones can make a “perfect” master sound artificially split and flat. The Signature path is built to feel inhabited.

Naught does not try to win a transparency war it never entered. Dry exists so the war can be declined honestly. Wet exists so the listener has to choose: a file that plots like a wire, or a wave that measures “worse” and behaves like a performance. Same master. Two truths. That dare — perceptual realism over a prettier residual — is exactly the argument the product was built to provoke.

Canonical copy also on [naughtaudio.com](https://naughtaudio.com) → Research.

---

# Controls guide (plain language)

You do **not** need to be an audiophile to use NAUGHT. Start with defaults, load music, press Play. Use this section when you wonder what a control does.

**Quick start**

1. **Load Folder** (or **Load Audio**) — pick your music. You can also drop files onto the window. They are added to the playlist.  
2. Optional: **Load IR** — pick a reverb “space” file (impulse response).  
3. Leave **Exclusive** ON if you want best sound and can give NAUGHT the sound device.  
4. Press **Play**.  
5. Adjust **Master Wet** first. **Master Dry** is the level only while Dry Mode is on. Open a stage plate only when you want more space or color. The pointer turns into a hand on **Naught Horn**, **Naught Console**, **Naught Kernel**, **Naught Limiter**, **Naught Multi-Band Tape**, and **Soft Clip Dry**.

**Tip:** If something sounds broken after changing **Exclusive** or **Buffer Size**, press **Stop**, change the setting, wait for the status line, then **Play** again.

**Hover:** rest the pointer on a control for about a second. A short tip explains what it does (same language as the tables below). Long playlist names also show the full title on hover.

---

## Transport & library

| Control | What it does (simple) | When to touch it |
|---------|------------------------|------------------|
| **Load Audio** | Adds one song to the playlist. The songs already there stay. An empty list prepares that file and waits for Play. | Single tracks. |
| **Load Folder** | Adds a folder of supported music to the playlist. The songs already there stay. An empty list prepares the first file and waits for Play. A folder that already has songs plus album subfolders also picks up the audio in those subfolders, one level down. An empty folder still walks the whole tree. | Albums / libraries. |
| **Load IR** | Loads a reverb impulse (the “room” or hall imprint). | After you have music; shapes the wet space. |
| **Play / Stop** | Starts or stops playback. Green = ready to play; red = playing. **Stop during a playlist crossfade clears the blend**, so the next Play starts clean. | Main control. |
| **Playlist** | List of loaded tracks. Click a row to switch tracks (keeps Exclusive; short mute, cosine unmute, then the next file — including the last row). Right-click a row for Play, Remove, or Show in Explorer. The right-click itself does not start the row. Highlight with Up or Down, then Enter or Space plays that row; the same key again stops. Left and Right change song only while the playlist has focus. Delete or Backspace removes the highlighted row and does not start the next one. Neither key clears the list. The list, the row you left, the playhead, and the two masters come back on the next launch. Press Play. That does not open Exclusive by itself. Long names cut with **…** at a readable size; hover for the full title (Unicode filenames included). | Pick a song; don’t need to reload the folder. |
| **Find** | The box above the list. A few letters highlight the first loaded filename that contains them. The song that is playing stays put. Enter or Escape returns to the list. | Jump to a row in this album. |
| **Remove** | Removes the highlighted row. The song keeps playing unless that row is the one playing. If nothing is highlighted, the status line says to highlight a row first. | Left side of the bar above the playlist. |
| **Seek bar** | Scrub through the current track (drag). While Exclusive or playback is live, the length comes from the clock and the jump runs on a worker. | Jump in the song. |
| **Waveform** | The picture of the loaded file, in the space under CPU Affinity, on the same glass as the playlist. Click it to move through the song. The scan stays off the audio thread. | Empty until a file is loaded. |
| **Level meter** | Vertical L and R bars under Naught Limiter, on the same glass as the playlist, down the right side. | Read-only. Peak, LUFS, and correlation stay on the floor line. |
| **Clear Playlist** | Empties the list and stops playback. The clocks and the waveform go empty. Exclusive stays open. Play then asks for a file. No key does this. | Right side of the bar above the playlist. |
| **Prev / Next** | Step to the previous or next playlist row. Same step as Left and Right. | Under the playlist. An empty list does nothing. |
| **Drop** | Drop audio onto the window. The files are added to the playlist. Playback keeps going, and the playing row stays put. | An empty list selects the first row and does not start it. Press **Play** to start that row. |
| **Time labels** | Show current time and length. | Read-only. |
| **Status billboard** | Top message strip. While a file is playing it shows Title - Artist when those tags exist, otherwise the filename, plus the track index and the DSD landing. Settings feedback and errors use the same strip. Letters keep **Unicode**; fancy dashes/quotes are flattened so the font cannot tofu. | Read when something changes. Hover any other control for a tip. |

**Supported music types:** The player opens WAV, AIFF, FLAC, and Ogg Vorbis (`.ogg`). MP3 and WMA go through the Windows Media reader in the player. M4A, AAC, and Opus do not open. Stereo DSF and uncompressed DFF open as 176.4 kHz PCM (44.1 family) or 192 kHz PCM (48 family) through Concert. The billboard names that landing. That is a conversion, not bit-perfect DSD. DST, mono, multichannel, and rates that land on neither do not open, and the status line says which of those it was. An impulse can be WAV, FLAC, AIFF, or Ogg Vorbis. A DSD file does not open as an IR.

---

## Volume & reverb mix

| Control | What it does (simple) | Beginner guidance |
|---------|------------------------|-------------------|
| **Master Wet** | Loudness while Dry Mode is off. **0.0 dB** is unity. | **Start here.** If it’s too quiet or too loud, this is the first fix. |
| **Master Dry** | Loudness while Dry Mode is on. **0.0 dB** is unity. The Dry Mode checkbox does not move either master. | Set it when you want the plain track at its own level. |
| **Dry / Wet** | Balance between the **dry** signal (the recording itself) and the **wet** signal (reverb/space/processing). Higher = more “in a room / hall.” It lives on the **Naught Kernel** plate. | Leave near Concert default (155%) until you understand reverb. 0% = mostly dry song; higher % = more effect. |
| **Reverb Gain (dB)** | How strong the reverb engine is driven (how “loud” the space is inside the wet path). On the **Naught Kernel** plate. | Concert is +1.6 dB. Raise for bigger halls; lower if reverb drowns the music. |
| **Wet Output (dB)** | Final volume of the wet (effect) path after reverb. On the **Naught Kernel** plate. | Concert is +2.2 dB. Fine-tune reverb level without changing the dry song as much. |

With **Naught Kernel** on and an IR loaded, **Dry / Wet**, **Reverb Gain**, and **Wet Output** also scale the early kernel and the Gardner hall tail. Concert positions (155% / +1.6 dB / +2.2 dB) are scale 1, the current hall. Move any of the three and the room follows, both quieter and louder. The early kernel stores Concert’s **0.14** and can rise with that room, up to a ceiling of **0.42**.

**Exact steps:** click the slider, then the left and right arrows move one step. Dry/Wet is 1%. Reverb Gain and Wet Output are 0.1 dB. Warmth is 0.1. A mouse drag is the same step, one pixel at a time, starting from the value you already have. The seek bar still jumps to the spot you click.

**dB** = decibels, a loudness scale. **0 dB** ≈ “unity” (no boost/cut). Positive = louder; negative = quieter.

---

## Sound device & performance

| Control | What it does (simple) | Beginner guidance |
|---------|------------------------|-------------------|
| **Exclusive** | When ON, Naught takes the device directly (low latency, no other app mixed in). The sound is still Concert, not an untouched file. When OFF (**Shared**), Windows mixes Naught with other apps. Before the device opens, a checked box is the request. Once a device is open, the box matches that client. If Exclusive was requested and the open fails, the box unchecks. Hover the label for the same tip. | **ON** for focused listening. **OFF** if you need YouTube/Discord/system sounds at the same time. Toggle either way: short mute, then auto-resume if that mode actually opened. |
| **Buffer Size** | How much audio is prepared per slice. Shared offers **512 / 1024 / 2048**. Exclusive can also show **128 / 256**. Startup will not open below **512**. **Larger = more stable, more delay.** | Ship default **2048** is safest. Only lower if you need lower latency and the PC stays clean. |
| **Upsampling** | Extra internal processing stages for the “warmth/soft-clip” path (Off, x2, x4, x8, x16). Higher = more CPU. | Ship default **x2**. Use **Off** on weak laptops. Don’t jump to x16 unless the machine is strong and sound stays clean. |
| **CPU Affinity** | Which CPU cores the player prefers. **Auto** (default), cores 2–7, Ryzen/Intel specialty options, or **Off**. Off lets Windows place the audio thread. The decoder and the window stay on separate cores. Pro Audio priority stays. | Leave **Auto**. **Off** is optional. Loading Signature / Concert returns the combo to Auto. |
| **Purity Mode** | Asks Windows to treat the audio thread as higher priority (extreme). The checkbox and the priority flag stay together. Concert checks the box and sets the flag. Hover for the tip. | Optional. ON for critical listening sessions; OFF is fine for normal use. |

---

## Tone & character (the “NAUGHT sound”)

**Stage plates.** Rest the pointer on a stage name and it turns into a hand. That hand is how you find the plates. Click the name to open its plate. Click that same name again, or **Close**, to put it away. The **checkbox** only turns the stage on or off. One plate at a time. A value you set while a stage is off is kept, and you hear it when the checkbox is on. The hand sits on the words. Dry Mode, Bypass Reverb, Exclusive, and Purity keep the normal pointer.

| Name | What the plate holds |
|------|----------------------|
| **Naught Horn** | Air and Bite |
| **Naught Console** | Presence and Drive |
| **Naught Kernel** | Early mix, Dry/Wet, Reverb Gain, and Wet Output |
| **Naught Limiter** | Threshold, Ceiling, and Release |
| **Naught Multi-Band Tape** | The seven tape bands |
| **Soft Clip Dry** | Warmth Drive, and Off, Tape, Tube, Diode, Crest, FET, or Sag |

| Control | What it does (simple) | Beginner guidance |
|---------|------------------------|-------------------|
| **Dry Mode** | One switch (right column) that turns off the signature effects stack so you hear the plain recording. **OFF restores your previous settings.** Touching a stacked control (Tape, Kernel, Soft Clip, Console, Horn, Limiter, Bypass, Saturation, Warmth, wet sliders, upsample, preset, …) **exits Dry**, restores the snapshot, and **keeps the control you just moved**. | Use for A/B “room vs track.” Default **OFF**. See the Dry Mode section below. |
| **Soft Clip Dry** | Analog warmth: gentle saturation on the dry path so peaks don’t hard-clip. Hover for the tip. | ON by default. OFF for a colder, more clinical dry tone. |
| **Warmth Drive** | How hard that warmth is pushed. It lives on the **Soft Clip Dry** plate. The top of the slider plateaus in the tape, console, and soft-clip curves. Concert is **5.45x**. The step is 0.1, and 5.45 stays put. | Higher = thicker until that plateau; lower = cleaner. Leave it at 5.45x for the Concert sound. |
| **Saturation Type** | Flavor of that warmth: **Off**, **Tape (tanh)**, **Tube (atan)**, **Diode**, **Crest**, **FET**, or **Sag**. On the **Soft Clip Dry** plate. | Concert is Tape. Tube, Diode, Crest, FET, and Sag are different curves. Off skips that sat path. Soft Clip off does not zero the warmth number. |
| **Full Fixed-Point Path** | Q30 is the live Signature wet identity. | **No user toggle** (hidden). The old switch only poked an unused engine. |
| **Naught Kernel** | Short early-reflection nose of a **loaded** impulse. Silent until **Load IR**. The plate holds Early mix (Concert **0.14**), Dry/Wet, Reverb Gain, and Wet Output. The ceiling is **0.42**, so a louder room can raise that nose. OFF still leaves the longer early FIR and the late tail if Bypass is off. | ON by default (Concert). The name opens the plate. The checkbox only turns the kernel on or off. |
| **NAUGHT Console** | Console-style tone color (mix desk character). The plate has Presence (Concert **1.00x**) and Drive (Concert **1.00x**). Drive at 1.00x keeps the Concert warmth formula. | ON for signature; OFF for a cleaner path. The name opens the plate. |
| **NAUGHT Horn** | Forward “horn/presence” lift in the mid-highs. The plate has Air (Concert **1.00x**) and Bite (Concert **1.02**). | ON for signature edge; OFF if too bright. The name opens the plate. |
| **NAUGHT Limiter** | Keeps peaks from blowing past a ceiling (safety + loudness control). Threshold, Ceiling, and Release are sliders on its plate. | Leave ON unless you know you want unlimited peaks. The name opens the plate. The checkbox only turns the limiter on or off. |
| **Bypass Reverb** | Turns off the room: kernel FIR, early FIR, and the late tail. Tape, console, horn, limiter, and soft-clip stay. | Use to A/B “with room” vs “no room.” No room until **Load IR**. |
| **NAUGHT Multi-Band Tape** | Master switch for tape. **Warmth Drive** is the full-band glue. The 7-band panel is live: drive, compression, and roll-off change that lane. Enabled off bypasses the lane and keeps the sound. | ON for signature glue. Click the **name** to open the panel. The checkbox only turns tape on or off. Concert lane drives are light (about 1.10–1.20). |

---

## Limiter plate

Click the **Naught Limiter** name. The checkbox does not open this plate. Concert is **−1.8 dB** / **−0.3 dB** / **500 ms**.

| Control | What it does (simple) |
|---------|------------------------|
| **Threshold** | How loud a signal must get before limiting starts. Slider is **−3 to 0 dB**, the range the limiter uses. Lower = sooner. Click the slider: arrows and the mouse move **0.1 dB**. |
| **Ceiling** | Maximum peak allowed out. Slider is **−1.0 to −0.3 dB**, the range the limiter uses. Click the slider: arrows and the mouse move **0.1 dB**. |
| **Release** | How fast the limiter lets go after a loud peak. Longer = smoother, more “glued”; shorter = faster recovery. Range **50–500 ms**. Click the slider: arrows and the mouse move **10 ms**. |

---

## Crossfade

| Control | What it does (simple) |
|---------|------------------------|
| **Crossfade** | The box starts checked. On is the album blend. Off is gapless: the last sample of a song, then the first of the next. The desk stays up. Uncheck and the billboard says Gapless. Check it and the billboard says Crossfade: ON. A saved session keeps the last choice. Loading Signature does not force the box. |
| **Crossfade length** | When a playlist track ends and the next begins, how long the blend lasts (about 0.2–8 seconds). **Stop** during that blend clears it. The next **Play** starts clean. Click the slider: arrows and the mouse move **0.1 s**. | Short ≈ almost instant handoff. Longer ≈ smoother DJ-style overlap. Default ~0.3 s is a good start. |

---

## Multi-Band Tape panel (7 bands)

Opens when you click the **Naught Multi-Band Tape** name. The checkbox only turns tape on or off. **Warmth Drive** on the Soft Clip plate is the full-band glue. These lane sliders are live: drive, compression, and roll-off run on that lane in Q30. Enabled off bypasses the lane and keeps its sound. Loading a preset publishes the lanes immediately. Loading **NAUGHT Signature Sound** writes the Concert lanes (about 1.10–1.20). Click a lane slider: arrows and the mouse move **0.1**, or **100 Hz** on cutoff. The lanes run from deep bass to airy highs:

| Band (typical) | Frequency region (plain English) |
|----------------|----------------------------------|
| **Sub** | Very low bass / rumble |
| **Low** | Bass |
| **LoMid** | Low mids (body, warmth) |
| **Mid** | Core midrange (vocals/instruments body) |
| **HiMid** | Upper mids (presence, edge) |
| **High** | Treble |
| **Air** | Very high “air” / sparkle |

**Per band:**

| Control | What it does (simple) |
|---------|------------------------|
| **Enabled** | That band’s tape processing on/off. |
| **Drive** | How hard that band is “hit” into tape saturation. Higher = more grind/glue in that range. |
| **Comp** | Compression on that band (evens out loud/soft). |
| **Threshold / Ratio** | When compression starts and how strongly it squashes. |
| **Roll-off** | Soft high-cut on that band (darkens the top). |
| **Cutoff** | Where that roll-off starts (Hz). |

**Close** dismisses the panel. Background art is decorative only (does not change sound by itself).

---

## Presets (if shown)

| Control | What it does (simple) |
|---------|------------------------|
| **Presets** | Sixty-five factory voices. **Naught Signature Analog** reloads Concert. The first forty-one stay. **Latch**, **Beam**, **Rail**, **Plush**, **Clear**, **Plain**, **Level**, **Crisp**, **Ease**, **Dusk**, **Shade**, **Hush**, **Hull**, **Core**, **Waist**, **Gleam**, **Spire**, **Bow**, **Grin**, **Arch**, **Span**, **Bind**, **Clamp**, and **Grip** fill the last empty curve-and-region seats. A saved name below those sixty-five loads that file. Save under a new name to keep a variation. The player opens on the last factory voice you chose. A fresh install opens on **Naught Signature Analog**. |

---

## “What should I leave alone?”

Safe daily driver (HF/HK Concert intent):

- Exclusive **ON** (or OFF if you need other apps’ sound)  
- Buffer **2048**  
- Upsampling **x2**  
- Kernel **ON**  
- Q30 is always the Signature wet path (no Fixed-Point toggle)  
- CPU Affinity **Auto**  
- Tape / Console / Horn / Limiter **ON** as shipped  
- **Master Wet** to taste. **Master Dry** is the level while Dry Mode is on  

Only change more controls after you’re comfortable with Play/Stop and volume.

---

## Naught Skin (look only — not sound)

Near the preset controls is a combo labeled **Naught Skin** (it sits where the old Vision button was).

| Choice | What you get |
|--------|----------------|
| **Luxury Warm** (**default**) | Warm listening-room art, classic plate art, lime / gold-green UI accents. |
| **CosmoNaught Cyan** | Alien / cyan-neon chamber art, cyber plate art, cyan UI accents. This choice lasts for this session only. |
| **Control Room Amber** | Master control room from the engineer’s chair, classic plate art, hot amber UI accents. This choice stays on the next launch. |
| **Concert Hall** | A house seat facing a horn array, classic plate art, signal-yellow UI accents. This choice stays on the next launch. |
| **No Background** | Blank black field. Lime frames stay. This choice stays on the next launch. |

**Important:** Skin swap is **appearance only**. It does **not** change the audio engine, Exclusive mode, buffer size, or any DSP. Safe to flip anytime (including while stopped or playing).

Luxury Warm is the first-launch skin. Choosing Control Room or No Background stays on the next launch. CosmoNaught Cyan does not. A later launch with neither of those saved comes back to Luxury Warm. Remove and Clear Playlist use the same accent as the rest of that skin.

**Naught Vision (beta):** The Vision button is **hidden for now**. The feature still exists in the code, but it needs a local ComfyUI / Flux Schnell setup and is **not** plug-and-play. Most users would think it was broken without a long install. See advanced Vision notes later in the README if you want to set it up yourself.

---

## Dry Mode toggle (new — plain English)

### What it is (for non-audiophiles)

**Dry Mode** is a single switch on the **right column** of the player (limiter side). **Naught Kernel** is in the main toggle row, next to Multi-Band Tape.

Think of Naught’s normal sound as “the recording plus a concert room and some analog color” (space, tape, warmth, gentle peak control). **Dry Mode turns that stack off** so you hear the track itself — no hall, no tape glue, no horn lift — just the file through the player.

You do **not** need to know what reverb, IR, or soft-clip mean. Flip **Dry Mode ON**, press Play, compare. Flip **Dry Mode OFF** and your previous settings come back automatically. **Master Dry** is the level while this is on. **Master Wet** is the level while this is off. The toggle does not move either slider.

| Dry Mode | What you hear |
|----------|----------------|
| **OFF** (default) | Your current setup (Concert / Signature defaults unless you changed them) |
| **ON** | Plain recording path — effects and color modules off |

**What it does under the hood (still plain language):** saves a snapshot of your effect toggles, then turns off reverb/space, tape, soft-clip warmth, console, horn, kernel, limiter, sets wet mix to zero, saturation to Off, and upsampling to Off. Turning Dry Mode **off** restores that snapshot. Touching one of those stacked controls also leaves Dry: the snapshot comes back, then the control you touched stays on the new setting. It does **not** change Exclusive/Shared, buffer size, volume, skin, or playlist.

**Good for:** A/B “is the room helping?”, critical listening to the master, checking if something is “the track” vs “the processing.”  
**Not required for daily use** — leave it off if you like the full Naught sound.

**Billboard:** when you enable it you’ll see a short status like *Dry Mode ON - plain recording path…*; when you disable it, *previous settings restored*.

---

## How to get the driest signal possible (plain English)

**Fast path:** turn **Dry Mode ON** (right column). Done.

**What “dryest” means here:** as close as possible to the plain recording leaving the player — **no reverb/space**, **no signature color**, **no tape/warmth/presence** — just the file (with only the unavoidable player plumbing: decode, buffering, volume, and your device).

You do **not** need to understand DSP. Prefer **Dry Mode**. The manual checklist below is only if you want to turn the stages off yourself. The sliders named below live on the stage plates. Click the stage name to reach them.

### Before you start
1. **Load** a track (**Load Audio** or **Load Folder**).  
2. Press **Stop** if something is playing (easier to flip toggles calmly).  
3. Set **Master Wet** to a comfortable level (you can fine-tune after). While Dry Mode is on, use **Master Dry**.

### Recommended: use the Dry Mode toggle

1. Find **Dry Mode** on the **right column**.  
2. Turn **Dry Mode ON**.  
3. Press **Play**.  
4. When finished comparing, turn **Dry Mode OFF** to restore your previous settings.

### Manual step-by-step (optional — Dry Mode already does this)

**A. Kill the wet / reverb space**

1. Turn **Bypass Reverb** **ON** (bypassed = reverb path off).  
   - *If you don’t see Bypass Reverb:* push **Dry / Wet** (or Wet mix) all the way toward **dry / 0%**.  
2. Optional but clearer: lower **Reverb Gain** and **Wet Output Gain** to minimum so wet stays quiet even if mix moves later.  
3. You do **not** need an IR loaded for dry listening. If one is loaded, that’s fine as long as reverb is bypassed / wet is zero.

**B. Turn off signature color modules**

Turn these **OFF** one by one:

4. **Multi-Band Tape** (or Multiband Tape) — **OFF**  
5. **Soft Clip Dry** (analog warmth on the dry path) — **OFF**  
6. **Console** — **OFF**  
7. **Horn** — **OFF**  
8. **Kernel** (Naught Kernel) — **OFF**  
9. **Limiter** — **OFF** if you want zero peak management (optional: leave **ON** for safety on hot masters; it is not “reverb,” but it can change loudness shape)

**C. Clean the character sliders**

10. **Warmth Drive** — lowest / zero if Soft Clip is already off (harmless either way).  
11. **Saturation Type** — **Off** (if the combo offers Off / Tape / Tube).  
12. **Upsampling** — set to **Off** (or lowest). Higher ups is for soft-clip/OS character; dry path doesn’t need it.

**D. Device path (optional for “dryest + cleanest delivery”)**

13. **Exclusive** — leave **ON** for focused listening (best path to the DAC).  
    - Use **OFF (Shared)** only if you need other apps making sound at the same time. Shared opens at 48 kHz, then 44.1 kHz, so those apps can play.  
14. **Buffer Size** — leave **2048** unless you know you need lower latency.  
15. **CPU Affinity** — leave **Auto**.  
16. **Full Fixed-Point** — no user toggle (hidden). Q30 is always the Signature wet identity. Not required for dry listening.

**E. Play and check**

17. Press **Play**.  
18. You should hear the track **flat and dry** — no hall, no tape glue, no horn lift.  
19. If it still sounds “wet” or huge: double-check **Bypass Reverb** is ON and **Dry/Wet** is fully dry, and that **Kernel** and **Tape** are OFF.

### Quick “dry checklist” (copy this)

| Control | Dry setting |
|---------|-------------|
| **Dry Mode** (preferred) | **ON** |
| Bypass Reverb | **ON** |
| Dry / Wet | **Fully dry / 0** |
| Multi-Band Tape | **OFF** |
| Soft Clip Dry | **OFF** |
| Warmth Drive | **Min** |
| Saturation Type | **Off** |
| Console | **OFF** |
| Horn | **OFF** |
| Kernel | **OFF** |
| Limiter | **OFF** (or ON for peak safety) |
| Upsampling | **Off** |
| Master Wet | To taste while Dry Mode is off |
| Master Dry | To taste while Dry Mode is on |

### Getting back to the “Naught sound”

- Turn **Dry Mode OFF** (restores the snapshot taken when you enabled it), **or**  
- Use a **preset** (e.g. Signature / Concert-style) if available, **or** turn Tape, Soft Clip, Console, Horn, Kernel, Limiter back **ON** and set wet/reverb to taste.  
- Skin choice (CosmoNaught Cyan / Luxury Warm) does **not** need to change for dry vs signature — only the toggles above matter for the signal.

### What dry mode is *not*

- It is **not** a separate “bit-perfect lab meter” mode.  
- Exclusive still depends on your Windows device and sample-rate match.  
- The player still decodes and buffers the file; “dry” means **no signature wet/color stack**, not “zero software at all.”

---

# CURRENTLY SHIPPING — technical inventory (HF core + HJ/HK polish)

**Audio core tag:** HF clean exclusive soak (VoidBuffering, kernel ON, ups x2).  
**UI/device polish:** HJ fixed window, quit releases exclusive, multiband bg; **HK** exclusive rebuild + ASCII status.  

**Restore (audio):** `_restore_points/ship_HF_clean_audio_*`  
**Restore (UI+exclusive):** `_restore_points/ship_HJ_ui_exclusive_*`  

This section is the technical inventory (compile-time flags, defaults, audio graph, DSP, UI, OS integration). Where it disagrees with the **CURRENT RELEASE** chapter at the top, that chapter wins.

---

## 1. Ship compile flags & Concert defaults

| Flag / constant | Ship value | Meaning |
|-----------------|------------|---------|
| `kUseWorkerWetPath` | **false** | Wet stays on the audio thread (no worker pipeline lag) |
| `kUnifiedSignatureBlock0` | **true** | Full signature wet path from early blocks (no multi-second stagger) |
| `kUseFreshWetBus` | **true** | Dual wet-bus architecture available |
| `kUseProCrossfadeTransition` | **true** | Box on: natural advance is the dual-transport blend. The box starts checked. Off is gapless abutment, not the old micro-seam. |
| `kEnableQuietThermalGuard` | **false** | Prefer performance over thermal throttle path |
| `kVoidKernelDefaultOn` | **true** | VoidKernel early-FIR ON by default |
| `kSignatureUpsampleFactor` | **2** (UI x2) | Softclip oversample stages from UI factor |
| `kSignatureDefaultBuffer` | **2048** | Concert / DAC soak default |
| `kSignatureCpuAffinityId` | **1** (Auto) | Smart affinity detection. Ship default. |
| `kCpuAffinityOffId` | **6** (Off) | Unpin the audio callback only. Decoder and window stay split. Not the Concert default. |
| `kLiveOversampleMaxStages` | **4** | UI max live OS = x16 (2^4) |
| `kEnableLiveOversample` | **true** | Polyphase softclip OS enabled |
| `kProCrossfadeDefaultSec` | **0.3 s** | Natural handoff length (UI 0.2–8 s) |
| `kProCrossfadePrepLeadSec` | **1.25 s** | Open next reader early (no dual play until blend) |
| Full fixed-point | **ON** | Q30 identity path for signature processing |
| Exclusive | **ON** (Concert) | WASAPI exclusive preferred |
| Soft Clip Dry | **ON** (Concert) | Warmth on dry path available |
| Multiband tape | **ON** (Concert) | Warmth glue, then a live 7-band split. Concert lane drives are light. |
| Limiter / Console / Horn | **ON** (Concert) | Signature color stack |

**Concert signature levels (representative):** dry boost ≈ **1.21**, FDN blend ≈ **0.45** (not scaled by the room sliders), kernel wet **0.14** stored under a **0.42** ceiling, Gardner mix constant **0.18**. Dry/Wet 155%, Reverb Gain +1.6 dB, and Wet Output +2.2 dB are room scale 1. Wet output / reverb gain / IR scale are the Concert knobs (`kSignatureConcertDryBoost`, `kSignatureFdnBlend`).

---

## 2. Application architecture

```text
┌─────────────────────────────────────────────────────────────┐
│  UI (message thread)                                        │
│  Playlist · Load File/Folder/IR · Transport · Knobs · Timers│
│  SeekUpdateTimer: UI clock from audio atomics while playing │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│  WASAPI device (Shared or Exclusive)                        │
│  openWasapiOutput · soft/hard rate match · buffer reconfig  │
└───────────────────────────┬─────────────────────────────────┘
                            │ audio callback (RT)
┌───────────────────────────▼─────────────────────────────────┐
│  MainComponent::getNextAudioBlock                           │
│  mute/reconfig guards → pro-xfade OR transport pull → DSP   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│  Decode / transport chain                                    │
│  AudioFormatReaderSource → [optional halfband 2:1] →        │
│  VoidBufferingAudioSource → AudioTransportSource            │
│  Dual next-leg for pro-xfade (own rate convert + buffer)    │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│  TimeSlice readahead (highest prio, cores 0,1,6,7)          │
│  VoidBuffering: 32k chunks, multi-chunk, sourceLock, prefill │
└─────────────────────────────────────────────────────────────┘
```

**Binary:** `Builds\VisualStudio2022\x64\Release\App\VoidPlayer_Clean.exe`  
**Stack:** JUCE 7.0.9 · Visual Studio 2022 x64 · Windows MMCSS / WASAPI  

---

## 3. I/O, formats, device policy

### Playback formats (folder / file load)
WAV, AIFF, FLAC, and Ogg Vorbis (`.ogg`). MP3 and WMA go through the Windows Media reader in the player. M4A, AAC, and Opus do not open.

Stereo `.dsf` and uncompressed `.dff` open as PCM through Concert (`v3.10.JK`). A 44.1 kHz-family rate integer-divides to **176.4 kHz**. A 48 kHz-family rate integer-divides to **192 kHz**. DSF bytes are read least-significant bit first. A two-stage Kaiser low-pass on the readahead thread stays at 0 dB through 20 kHz and is about 110 dB down by 21 kHz. SACD level is aligned by 6 dB, because 0 dB SACD is 50 percent modulation. Horn, Console, Soft Clip, and tape glue keep their Concert numbers. The billboard says **DSD as 176.4 PCM** or **DSD as 192 PCM**. Not bit-perfect. DST, mono, multichannel, and DSD rates that integer-divide to neither landing do not open. Load IR does not take DSD.

### IR load
WAV, FLAC, AIFF, or Ogg Vorbis into the convolution / kernel path (`Load IR`).

### Device
- **WASAPI Exclusive** (ship preference) and **Shared** fallback.
- **Native rate hard/soft match:** exclusive prefers **file sample rate** when possible (e.g. 96k FLAC → exclusive 96k).
- **Rate policy when rates differ:**
  1. **Native match** (file ≈ device) → direct attach, OS stages free to UI.
  2. **Exact 2:1** (e.g. 96k→48k) → **`VoidHalfbandDecimate2Source`** (HQ symmetric halfband) + buffering. Soft-clip OS stays at the selected depth. A late callback still sheds it.
  3. **Other ratios** → hidden Kaiser-sinc **polyphase** (`VoidPolyphaseResample`, `kUsePolyphaseSrc = true`, **128 taps / β=11**, 256-phase tables). Soft-clip OS stays at the selected depth. A late callback still sheds it. JUCE resample only if the flag is off.
- **Buffer reconfig (soft-first):** change buffer without killing exclusive client when possible; restore previous setup on fail; hard reopen only if device null; resume playback.
- **Buffer UI:** Shared **512 / 1024 / 2048**. Exclusive can also show **128 / 256**. Startup will not open below **512**.

---

## 4. Decode & readahead (`VoidBufferingAudioSource`)

Replaces JUCE `BufferingAudioSource` for ship playback (JUCE maxChunk=2048 + **clear-to-silence on miss** caused mid-track holes).

| Property | Ship behavior |
|----------|----------------|
| Chunk size | **32768** samples |
| Multi-chunk / timeslice | Up to **8** chunks while cushion low |
| Ring depth | ≥ readahead request, ≥ ~1 s device rate |
| Prefill | ~**0.75 s** on prepare (before TimeSlice registers) |
| Exclusive cushion target | ~**5 s** decode ahead @ ≥88.2k; ~**2 s** below |
| RT path | Brief **ringLock** only — **never** decode under RT lock |
| Fill path | Decode into **scratch**, bulk commit; **sourceLock** sole owner of reader |
| Transport | `setSource(..., readAheadSize=0)` — **no second JUCE buffer layer** |
| Affinity | Fill: **0xC3** (0,1,6,7); exclusive audio: **0x3C** (2–5) |
| Diagnostics | `raMiss` on pump health; `VOID BUFFERING HD` log line |

---

## 5. Playlist, transport, transitions

### Playlist / library
- Load single file or **Load Folder** (bg scan, natural sort, cancel stale scans, SafePointer).
- ListBox playlist UI (frosted glass chrome); click = manual track select (hard cut, not pro-xfade).
- **HU:** live click keeps Exclusive (80 ms mute drain, then load). No cold `closeAudioDevice`, no UI-thread Concert preview, no IR purge on that path.
- **HV:** mute stays through attach/start; skip wrap `createReaderFor` of track 0 when clicking the last row; FDN/kernel clear on the muted callback; hold-join kept; ~5 ms raised-cosine unmute. Finite mute (24 blocks).
- Long names **ellipsis** at 14 pt (HS); hover row for the full title. Short names have no tip.
- Index / billboard “n/N: filename - playing” with **Unicode** letters kept (HS). Unsupported files still billboard and stop (no skip).
- Hover tips on transport, mix, device, character, limiter, presets, and the Multi-Band Tape panel (HT).

### Transport
- Play / Stop; seek bar; resume from `lastStoppedPosition` on Stop→Play where applicable.
- Master volume (log curve), wet mix, reverb gain, wet output gain.
- Crossfade length slider (pro path when multi-track natural end).

### Pro dual-transport crossfade (**ship natural advance**)
- **Main + next** `AudioTransportSource` / readers / rate-convert / buffering.
- Prep ~**1.25 s** before blend: open next, do **not** double-play until blend.
- Dry equal-power cosine/sine blend; wet gated / soft rebuild after commit (~**0.12 s** wet/lite open).
- Dry makeup ~**+1.6 dB** (`kProXfadeDryLevelComp`) so blend start isn’t a volume hole.
- Commit: move next → main, rate-policy re-attach, position continuity, short OS headroom, no endless elevated ring thrash.
- **Stop**, and the clean start of **Play**, clear a live blend (flags down, wet multiplier back to 1).
- Default length **0.3 s** (UI **0.2–8 s**).

### Gapless micro-seam
- Code remains in tree for lab / non-pro paths; **not armed** for playlist auto-advance when pro-xfade is ship (`kUseProCrossfadeTransition=true`).

### Manual track change
- Soft open / no equal-open thrash; FDN clear request patterns; open protect windows; factory mod reset on equal open where implemented.

---

## 6. Real-time audio callback order (conceptual)

1. **Hard mute / reconfig / quit mute** — silence only if latched.  
2. **Pro-xfade ownership** — blend / drain / main-live pull.  
3. Else **transport pull** (VoidBuffering → decode cushion) + NaN/soft clamp.  
4. **Signature wet path** (unified block-0): convert to processing domain → wet modules → post → out.  
5. **Softclip / oversample stages** (budget-aware; never kills WET/FDN/kernel feature set as “off,” only OS depth).  
6. **Limiter / makeup / unmute fades** as armed.  
7. **UI atomics** (`g_uiMainPosSec` / length) for seek bar while playing.  
8. **Diagnostics** only (late entry, raMiss, etc.) — no heavy String I/O on RT.

Exclusive path policy: **no lastGood inject / enterLate clear+return** that rewrites healthy audio (those caused audible pulse/stutter in earlier tags). Shared may still use limited silence-fill assist.

---

## 7. WET path & DSP modules (under the hood)

### 7.1 Fixed-point identity (Q30)
- Core wet bus and many stages use **int32 Q30** with **int64** accumulate and saturate.
- **SIMD:** AVX-512 when present, else AVX2, else scalar fallbacks (`useAVX512Global` / `useAVX2Global`).
- Dual **WetBusState** (fresh bus architecture) with FDN delay lines, FIR history, etc. per bus.

### 7.2 Early energy
| Module | Role | Ship notes |
|--------|------|------------|
| **Naught Kernel** (`VoidKernel`) | Short early-FIR sweetener | Default **ON**; load ≤128 taps; **RT process first 32 taps** (`kRtTaps`); Q30 MAC; AVX2 path. Wet ceiling **0.42**. Concert **0.14** is stored (`0.14 * room`). Gardner tail is `0.18 * room`. Room scale is 1 at Concert slider positions. |
| **Short FIR fallback** (`processPartitionedConvolutionQ30`) | Same early-IR job when Kernel is off | Time-domain FIR ≤128 taps. Late energy is Gardner tail or FDN (see 7.3). |
| **Short/long reflections** | Early reflection lattice pieces | Q30 + AVX2 variants |
| **Metallic tamer** | Tames harsh metal / HF glare | Q30 + AVX2 |

### 7.3 Late energy — IR tail or FDN
| Module | Role | When |
|--------|------|------|
| **Gardner-family UPC** (`VoidGardnerConvolve`) | Loaded IR after Kernel nose; FFT overlap-save, ≤196608 taps | Exclusive **44.1/48k** and **Shared**, IR loaded, flag on |
| **Feedback Delay Network** | 8-line FDN, Hadamard / Q30, allpass + damping | **No IR**, or Exclusive **≥88.2 kHz** (96k Exclusive cannot hold 768-part UPC) |
| **FDN blend** | Signature ~**0.45** wet mix of FDN into space | When FDN is the late engine |
| Unroll / fused paths | fdnUnroll-style optimizations in ship concert flags | FDN path |

### 7.4 Spatial / psychoacoustic stack (Q30 / fused)
| Module | Role |
|--------|------|
| **Quantum 4D spatial field** | Multi-axis spatial placement (`applyQuantum4DSpatialFieldQ30`) |
| **Lattice stack fused** | Short/long + related lattice in one RT pass |
| **Air model / air stereo fused** | Distance / air absorption IIR (Q30 state) |
| **Emotional placement** | Stereo emotional image |
| **Dynamic halo** | Moving halo / width energy |
| **Width LFO** | Slow width modulation (concert ~0.22 Hz class) |
| **Close mic / large room / mid focus / lead bite / bass firm / pan** | Concert tone shaping flags (signature preset bake) |

### 7.5 Dry-path & always-on hygiene
| Module | Role |
|--------|------|
| **DC removal** | Q30 / AVX2 DC blockers |
| **Naught zeroing** | Soft noise-floor / void-zero smoother |
| **Lightning transients** | Transient emphasis (tamed in concert) |
| **Strong DC blocker** | Extra subsonic control |

### 7.6 Color / glue (post / parallel)
| Module | Role | Default Concert |
|--------|------|-----------------|
| **NAUGHT Console** | Console-style tone | ON |
| **NAUGHT Horn** | Horn / forward presence | ON |
| **Soft Clip Dry + Warmth Drive** | Dry-path saturation | ON; Tape/Tube/Off combo |
| **Polyphase softclip OS** | Cascaded half-band stages from upsample factor | x2 ship; max x16 UI |
| **7-band multi-band tape** | Sub…Brilliance drive/comp/roll | ON; panel per-band |
| **NAUGHT Limiter** | True-peak style lookahead, Q30 delay/env | ON; threshold, ceiling, and release are sliders on the limiter plate |

### 7.7 Softclip / oversample budgeting (RT)
- UI factor → stage count (x2→1 stage … x16→4 stages).  
- **Post-miss / hard-blow:** temporary OS stage cap + short lite shed — **does not** feature-kill FDN/kernel/WET.  
- Halfband and Kaiser do not force the soft-clip stages off. A late callback still sheds them for a short hold.  
- Native exclusive + UI ups: power users free **x2…x16** (no permanent sample-rate hard cap after GF/HF policy).

### 7.8 What is **not** on the ship hot path
- **Worker wet path** (`kUseWorkerWetPath=false`) — scaffold remains, not live.  
- **Play first-block inject** — disabled.  
- **Quiet thermal guard** — off.  
- **Splash video startup** — deferred (not in HF startup).  
- Aggressive exclusive **lastGood** inject / enterLate silence rewrite — disabled for exclusive live path.

---

## 8. Neural / modulation / Oryaaa-class support systems

Present in ship tree and wired for signature behavior (not all are “audio math” every sample):

- **Neural void modulator** metrics / open reset on equal Play.  
- **Factory mod reset** on cold open (voidZero / fdnBlend / halo / emo cache).  
- **MajorClean / CCD / register pulse / commercial fortress** (Windows): 1 ms timer period, process priority, affinity stick, MMCSS Pro Audio CRITICAL on exclusive/purity.  
- **Persistence** of user prefs (buffer, ups, kernel, affinity, exclusive, etc.).  
- **Dream Vision** window module (UI companion).  
- **GUI background** embedded paint resource (listening-room art).

---

## 9. UI surface (shipping controls)

| Control | Function |
|---------|----------|
| Load Audio / Load Folder / Load IR | Library + impulse |
| Play / Stop | Transport |
| Playlist list | Track select |
| Seek bar | Position |
| Volume / Wet / Reverb Gain / Wet Output Gain | Levels |
| Exclusive toggle | WASAPI exclusive |
| Soft Clip Dry / Warmth Drive / Saturation type | Dry warmth |
| Full Fixed-Point | Integer identity path |
| Buffer size combo | Shared 512 / 1024 / 2048; Exclusive also 128 / 256. Startup will not open below 512. |
| Upsample combo | Off, x2, x4, x8, x16 |
| CPU Affinity | Auto (default), Cores 2–7, Ryzen Single-CCD, TR Node 0, Intel P-cores, Off |
| Kernel toggle | VoidKernel on/off |
| Console / Horn / Limiter / Multiband tape / Bypass reverb / Purity | Feature toggles |
| Limiter thr / ceiling / release | Dynamics |
| Crossfade length | Pro-xfade seconds |
| Status / billboard | Live status (Signature / track playing) |
| Multiband tape panel | 7 bands: enable, drive, comp, thr, ratio, roll, cutoff |

---

## 10. Threading & scheduling (Windows ship)

| Thread / role | Behavior |
|---------------|----------|
| **Audio callback** | MMCSS “Pro Audio” + TIME_CRITICAL when exclusive/purity; affinity **2–5** in Exclusive unless CPU Affinity is **Off** (then the callback is not pinned). Off does not unpin the decoder or the window. |
| **TimeSlice readahead** | Priority highest; affinity **0,1,6,7**; VoidBuffering fill |
| **Decoder pump** (legacy ring) | Low impact when pro-xfade (no permanent elevated ring); health logs |
| **Heavy reverb / IR / async** | Background where still used; not dual-decode with VoidBuffering source |
| **UI / message** | Load folder scans off-UI; no transport lock from timer while playing |
| **Affinity Auto** | Ryzen multi-core → prefer 2–7; hybrid Intel → P-cores; TR-class → Node 0 |

---

## 11. Logging & health (debug / soak)

Typical high-signal lines (Release may still emit via VOID_DBG where enabled):

- `CONCERT PRESET v3.10.HF: ... kernel=T ups=REAL_x2 eula=T voidBufferRtSafe=T ...`
- `VOID BUFFERING HD: ra=... chunk=32768 multi=8 rtDecodeLock=F`
- `RATE POLICY: native | halfband | juce resample`
- `CPU AFFINITY AUDIO PIN: mask=0x3C ... readaheadMask=0xC3`
- `PUMP HEALTH: ... raMiss=... lateEntry=... lastCbMs=...`
- `LOAD FOLDER HE: tracks=N`
- LoadTrack / pro-xfade commit / buffer soft OK / exclusive open lines

**Soak gate:** T1→T2 exclusive, past ~60 s mid-T2, `raMiss` stays 0, no silence holes.

---

## 12. Source map (primary ship files)

| Path | Role |
|------|------|
| `Source/Main.cpp` | App shell, main window |
| `Source/MainComponent.cpp` / `.h` | UI, device, RT callback, DSP orchestration |
| `Source/NaughtDsdFormat.cpp` / `.h` | Stereo DSF / uncompressed DFF as 176.4 or 192 kHz PCM |
| `Source/VoidBufferingAudioSource.h` | RT-safe large-chunk readahead |
| `Source/VoidKernel.cpp` / `.h` | Early FIR Q30 kernel |
| `Source/VoidConvolutionEngine.cpp` / `.h` | Partitioned IR engine |
| `Source/VoidAVXHelpers.*` | SIMD helpers |
| `Source/WorkerWetPath.h` | Lab worker scaffold (off) |
| `Source/DreamVisionWindow.*` | Companion UI |
| `Source/EULA.md` | Free personal use license |
| `Source/LICENSE_COMMERCIAL.md` | Commercial contact track |

---

## 13. One-page “what you hear” chain

```text
File (FLAC/WAV/…, or stereo DSF/DFF already converted to 176.4 or 192 PCM)
  → decode cushion (VoidBuffering, multi-second)
  → optional HQ halfband 2:1
  → dry transport samples
  → [pro-xfade dry blend at track edges]
  → early IR (VoidKernel short FIR  -or-  partitioned FIR)
  → FDN late space + reflections / lattice / air / 4D field / halo / emo
  → console / horn / tape bands / lightning / void-zero / DC
  → softclip + optional OS stages (from upsample UI)
  → limiter
  → master volume / wet gains
  → WASAPI exclusive or shared DAC
```

**Ship intent:** full Concert signature wet from early play, clean exclusive 96k-class albums, pro-xfade T1→T2, no mid-track silence holes, kernel ON + ups x2 by default, licensed under **EULA** for free personal use.


---

# Hardware & feature fit (v3.10.HF ship)

Practical guide so **low-spec** and **power** users can match settings to the machine. These are **starting points**, not hard locks — always raise load until clean, then stop one notch before trouble. Run the **Release** build **outside the debugger** when judging stability.

## Machine tiers (quick map)

| Tier | Typical hardware | Goal |
|------|------------------|------|
| **A — Low / laptop** | 4 logical cores or less, dual-core “budget” CPUs, older U-series, 8 GB RAM, shared/laptop DAC | Stable music + light signature; prefer Shared or Exclusive with **large** buffers |
| **B — Daily mid** | 6–12 logical cores (e.g. Ryzen 5/7 5000–9000, Intel 10th–14th 6c+), 16 GB RAM, NVMe, decent USB DAC | Full Concert HF path: exclusive, kernel ON, ups x2, long albums |
| **C — Power / HEDT** | 12+ cores, strong single-thread + cooling, 32 GB+ RAM, low-jitter DAC, optional multi-NUMA | Higher ups, denser IR, longer exclusive soaks, optional affinity experiments |

**HF Concert defaults** (what we soaked clean): Exclusive, buffer **2048**, upsample **x2**, VoidKernel **ON**, CPU Affinity **Auto**, full fixed-point / signature wet stack. That is the **Tier B** sweet spot on a modern multi-core (including multi-core Ryzen exclusive 96k).

## Feature cost (what each control actually spends)

| Feature | CPU cost | Real-time risk | Notes |
|---------|----------|----------------|-------|
| **WASAPI Exclusive** | Low *if* stable | High if buffer too small or cores contended | Best sound / bit-perfect intent; needs enough buffer + clean schedule |
| **Shared mode** | Low–med | Lower | Safer on flaky drivers / low cores; not the HF soak target |
| **Buffer size** | Lower buffer → **higher** RT pressure | Dominant knob for glitches | Bigger = more latency, far more headroom |
| **Upsample (Off…x16)** | Grows with factor (softclip/OS stages) | Med–high at x8+ | Ship **x2**; Off is lightest; x4+ is power-user |
| **VoidKernel** | Med (short early FIR) | Med at exclusive + high ups | Ship **ON**; Off frees headroom if CB is tight |
| **Partitioned IR + FDN wet** | High with long IR | High if IR huge *and* ups high | Long multi-minute IRs need RAM + CPU (tier B/C) |
| **Full signature color** (tape, console, horn, lattice, limiter, etc.) | Med stacked | Usually fine at HF defaults | Extreme Purity / bypass reverb for lowest load |
| **Pro dual-transport xfade** | Med briefly at transition | Med | Brief dual decode + blend; HF buffering covers it |
| **Native 96k exclusive** | Higher than 48k (more samples/s) | Higher | Prefer buffer **1024–2048**; halfband 96k→48k is cheaper if you stay at 48k device |
| **CPU Affinity Auto / 2–7** | Scheduling, not FLOPs | Can *reduce* glitches on multi-core | Leave **Auto** unless you know your topology |
| **Purity / MMCSS extreme** | Priority boost | Helps exclusive; can starve UI if OS is sick | Fine on dedicated listen rigs |

## Recommended recipes by tier

### Tier A — low-spec / thin laptop

**Aim:** Music plays clean; light wet if possible.

| Control | Start here | If you still glitch |
|---------|------------|---------------------|
| Mode | Shared OK; Exclusive only if rock-solid | Stay Shared |
| Buffer | **1024–2048** | Max **2048** |
| Upsample | **Off** or **x2** | **Off** |
| VoidKernel | **Off** | Off |
| Wet / IR | Short IR or Bypass Reverb | Extreme Purity / dry |
| Affinity | **Auto** | Auto |
| Rate | 44.1/48k device | Avoid forcing 96k exclusive |

You can still enjoy playlists and pro-xfade; don’t chase tiny buffers or high ups.

### Tier B — daily mid (HF Concert target)

**Aim:** Signature sound, exclusive albums, T1→T2 past mid-track without holes.

| Control | HF ship default | Optional stretch |
|---------|-----------------|------------------|
| Mode | **Exclusive ON** | — |
| Buffer | **2048** (soak-proven) | **1024** if latency matters and soak stays clean |
| Upsample | **x2** | **Off** if any raMiss/underrun; **x4** only after clean soak |
| VoidKernel | **ON** | Off only if exclusive + x2 still tight |
| Affinity | **Auto** (Ryzen multi-core → prefer 2–7; exclusive audio uses 2–5, readahead 0/1/6/7) | Manual **Cores 2–7** if you want it explicit |
| Wet stack | Concert / Signature full | — |
| File rate | 96k FLAC OK (native exclusive or halfband to device) | — |

This is the **“if in doubt, use this”** profile for modern 6–12 thread desktops and strong laptops.

### Tier C — power / Threadripper / cooled desktop

**Aim:** More depth without breaking RT.

| Control | Comfortable | Aggressive (soak first) |
|---------|-------------|-------------------------|
| Mode | Exclusive | Exclusive |
| Buffer | **1024–2048** | **512–1024** only after clean multi-track soak |
| Upsample | **x2–x4** | **x8–x16** if CB never late and no holes |
| VoidKernel | ON | ON |
| IR | Long halls / multi-second tails | Multi-minute IR + high ups needs **16–32 GB+** and cool CPU |
| Affinity | **Auto** | **Threadripper Node 0** on multi-NUMA; **Intel P-cores** on hybrid; avoid random manual pins |
| Background | Close heavy browsers/games | Dedicated listen session |

**Do not** start below **512** with max ups on a fresh machine — step up: ship default **2048** → lower buffer *or* higher ups one axis at a time.

## Control-by-control cheat sheet

### Buffer size
- **2048** — safest exclusive / 96k / full wet (HF default).  
- **1024** — good latency compromise on tier B/C.  
- **512** — viable on strong CPUs when soak is clean; was an earlier ship sweet spot for some DACs.  
- **256 and 128** — Exclusive only, and only if the combo shows them. More callback pressure with full wet. Startup will not open below **512**.  
- **16–64** — not in the combo.

### Upsample
- **Off** — lowest cost; still full signature wet without softclip OS stages.  
- **x2** — HF ship; modest cost, proven exclusive soak.  
- **x4** — tier B/C after x2 is boringly clean.  
- **x8–x16** — power tier; watch heat, CB duration, and mid-track holes.  
- Live UI tops out at **x16** for honest OS stages (older README lines mentioning 256×+ describe experimental / historical extremes, not HF ship defaults).

### VoidKernel
- **ON** — short early-IR character; HF default after clean soak with x2.  
- **Off** — free a slice of RT if exclusive underruns; partitioned long IR / FDN still available.

### Exclusive vs Shared
- **Exclusive** — preferred for bit-perfect-style path and HF soak; pair with adequate buffer + Auto affinity.  
- **Shared** — when the DAC/driver hates exclusive, or you’re on a noisy OS (meetings, many tabs).

### CPU Affinity
- **Auto** — leave it (detects multi-core Ryzen 2–7 preference, hybrid P-cores, TR-class Node 0).  
- **Cores 2–7** — same high-perf idea, manual.  
- **Ryzen Single-CCD (2–3)** — tighter pin; fine on small CPUs, less headroom than 2–7 on big Zen.  
- **Threadripper Node 0 / Intel P-cores** — use on the matching topology only.
- **Off** — the audio callback is not pinned (any process core; ideal processor cleared). The decoder and the window stay split. Exclusive does not force the audio thread onto cores 2–5. Not the ship default. Signature / Concert load returns the combo to Auto.

### Sample rate
- **48k exclusive** — easiest RT.  
- **96k exclusive** — more samples/s; use **1024–2048** buffer; HF buffering was built for this class.  
- File 96k → device 48k with **halfband 2:1** is often *lighter* than full native 96k exclusive if the DAC path is happier at 48k.

## Symptom → dial it back

| You hear / see | Try first |
|----------------|-----------|
| Mid-track silence hole, `raMiss` > 0 | Larger buffer; ups → Off/x2; keep Auto affinity; ensure Release not under debugger |
| Clicks every buffer / “tapping” | Stop inject-style recovery experiments; larger buffer; don’t thrash exclusive open |
| Only bad at T2 after xfade | Normal HF path should be fine; if not: buffer 2048, ups x2, short settle, don’t load huge IR mid-xfade |
| Fans scream, thermal throttle | Lower ups; shorter IR; close background load |
| Exclusive won’t open | Shared + 48k/2048; update DAC driver; try another buffer |
| Low-core machine struggles | Shared, buffer 2048, ups Off, kernel Off, light IR |

## One-line summary

- **Low-spec:** Shared or Exclusive, **2048**, ups **Off**, kernel **Off**, short IR.  
- **Most people (HF ship):** Exclusive, **2048**, ups **x2**, kernel **ON**, affinity **Auto**.  
- **Power users:** Same base, then **one** step at a time (buffer down *or* ups up *or* longer IR) and re-soak T1→T2 past a minute.


---

# v3.10.HF — SHIP-WORTHY RELEASE (July 2026)

**Status:** Clean exclusive playback restored to perfection (no mid-track stutter/dropouts). User soak passed with **VoidKernel ON** and **upsample x2**. Pre-splash restore point: `_restore_points/ship_HF_clean_audio_20260724_164534`. Splash video was explored after this tag and **reverted** so ship stays audio-stable; splash can return later.

**Copyright / authorship:** Timothy Hart Branton JR (README, licenses, source headers, version resource).

## What changed since the last README ship notes (post–v3.10.CC)

### Playback stability (exclusive 96k class)

| Tag | Change |
|-----|--------|
| **GZ** | UI seek timer no longer calls transport lock methods while playing (removed mid-track CB contention). |
| **GL / HF** | VoidKernel default policy refined for exclusive soak; **HF ships kernel ON** after user soak with kernel + x2 clean. |
| **HA** | Upsample ship default policy; T2 commit settle. **HF ships upsample x2** (power users still free Off…x16; no hard rate cap on OS stages for power use). |
| **HB** | Readahead core split: exclusive audio affinity **cores 2–5**; readahead TimeSlice **0,1,6,7**; `raMiss` diagnostics on pump health. |
| **HC / HD / HE** | **Root of ~30–45s T2 silence holes:** JUCE `BufferingAudioSource` (maxChunk=2048 + clear-to-silence on miss) replaced by **`VoidBufferingAudioSource`**. Large chunks (32k), multi-chunk fill, ~5s exclusive cushion, ~0.75s prefill. **HD:** decode never holds the RT ring lock (scratch → brief commit). **HE:** `sourceLock` so UI prefill cannot dual-decode with the fill thread; TimeSlice client registered only after prefill; RT queries use cached length/loop. |
| **HE** | **Load Folder crash fix** (ACCESS_VIOLATION in VCRUNTIME): same dual-decode race; SafePointer + scan generation cancel; extension-only filter off UI thread; playlist list paint under `playlistMutex`. |

### Rate / device / defaults (ship)

- **Exclusive native rate** path retained (file rate match when possible; halfband 2:1 when file≈2×device).
- **Signature / Concert ship defaults (HF):**
  - **VoidKernel: ON** (early-IR sweetener; mutually exclusive with partitioned early FIR when active)
  - **Upsample: x2**
  - Buffer class remains concert/signature selectable (2048-class exclusive soak proven in sessions)
  - CPU Affinity: **Auto** (multi-core Ryzen → cores 2–7; exclusive overlays audio to 2–5)
  - Pro dual-transport crossfade still ship for natural playlist advance
- Persistence still honors saved prefs when present; factory/Concert apply HF constants when keys are missing or preset is reloaded.

### CPU affinity (no further preset surgery required for ship)

- **Auto** + exclusive pin is the proven daily path (Ryzen multi-core: avoid 0/1 IRQ noise; readahead off audio cores).
- Manual options (**Cores 2–7**, **Ryzen Single-CCD**, **Threadripper Node 0**, **Intel P-cores**) remain specialty tools and are shippable as-is; perfect playback is primarily engine + exclusive schedule, not every mask being identical.

### Readahead / buffering architecture (HF)

```text
File reader
  → (optional VoidHalfbandDecimate2 when file≈2×device)
  → VoidBufferingAudioSource  (32k chunks, multi-chunk, sourceLock, RT-safe ring)
  → AudioTransportSource.setSource(..., readAheadSize=0)   // no second JUCE buffer layer
  → WASAPI exclusive callback
```

- Fill thread: highest priority, affinity mask `0xC3` (0,1,6,7).
- Exclusive audio thread: `0x3C` (2–5), MMCSS Pro Audio CRITICAL when exclusive/purity.
- On cache miss JUCE used to **clear to silence** with `lastCbMs≈1` — that mid-track “stutter” class is what VoidBuffering was built to eliminate.

### Pro crossfade / T2 (still ship)

- Dual transport natural advance; commit re-attaches with rate policy + readahead cushion.
- Exclusive path: no lastGood/enterLate inject that rewrites healthy audio (those paths caused pulse/stutter in earlier tags; diagnostics remain).
- UI clock from audio-thread atomics while live (no transport lock from timer).

### Load Folder (HE)

- Background scan; cancel stale scans; crash-safe attach of track 0 under mute settle.
- Ready state: playlist populated, press Play (no auto-play thrash).

### Restore / revert

| Path | Purpose |
|------|---------|
| `_restore_points/ship_HF_clean_audio_20260724_164534/` | Full `Source\`, licenses, jucer headers, and Release exe snapshot at HF clean-audio ship |
| Current tree after splash experiment | Splash work **reverted**; tree matches HF audio ship |

### Build (HF ship)

```text
MSBuild Builds\VisualStudio2022\VoidPlayer_Clean.sln /p:Configuration=Release /p:Platform=x64
```

Output:

```text
Builds\VisualStudio2022\x64\Release\App\VoidPlayer_Clean.exe
```

Confirm at startup (log):

```text
=== CONCERT PRESET v3.10.HF: fullCapBlock0 (... kernel=T ... ups=REAL_x2 ... voidBufferRtSafe=T sourceLock=T loadFolderSafe=T ...) ===
=== VOID BUFFERING HD: ra=... chunk=32768 multi=8 ... rtDecodeLock=F ===
=== AUDIO INIT OK: Windows Audio (Exclusive Mode) ===   (when exclusive path lives)
```

### Quick ritual (HF soak — ~album T1→T2 past 60s)

1. Run **Release** exe **detached from the debugger**.  
2. Exclusive ON, Concert/Signature defaults (kernel ON, ups x2, Auto affinity).  
3. Load folder → Play T1 full wet → natural pro-xfade into T2.  
4. Leave T2 running **past ~43–60s** (and preferably several minutes): no silence holes, no pulse train.  
5. Optional: `PUMP HEALTH` lines — `raMiss` should stay **0**.  
6. Load Folder again mid-session — must not crash; playlist + first track ready.

### Honest residuals (HF)

- Non–2:1 file/device rates still use JUCE transport resampling (exact 2:1 uses HQ halfband).  
- VS Output “CB LATE” under the debugger is still not a ship metric.  
- Splash (`VOID_SPLASH.mp4`) is **not** in the HF ship startup (attempted post-HF; deferred for a later session). File may still exist under `Source/` for future work.  
- Multi-hour exclusive soak remains good discipline, not an open HF blocker after the above gate.


---

# Prior stable release notes

The notes in this section describe **v3.10.CC** (July 2026). Buffer lists, the upsample default, and the 0.2 s crossfade below are CC. They are not the v3.10.KY contract. Current behavior is the **CURRENT RELEASE** chapter at the top.

# STABLE RELEASE — VOID PLAYER v3.10.CC (July 12, 2026)

**Status: SHIP-READY STABLE RELEASE CANDIDATE** — validated on real hardware by ear and by log, Release build **outside** the Visual Studio debugger.

## Where we are now

VoidPlayer_Clean has crossed from multi-month bug-hunt into a **stable concert-path player**: T1 and T2 sound the same, album transitions are near-gapless, manual track changes work, buffer size can be changed live without killing the device, and full-signature wet (IR + FDN + color stack) holds under WASAPI Exclusive without the historical silence / grit / dropout failure modes that blocked ship.

This section **adds** current release truth. Historical greetz, lore, and earlier phase notes below remain as written.

## Release identity

| Field | Value |
|--------|--------|
| **Engine / code line** | `VOID PLAYER v3.10.CC` (`Source/MainComponent.cpp` header) |
| **Concert log tag** | `=== CONCERT PRESET v3.10.CC: fullCapBlock0 ... ===` |
| **Ship date** | 2026-07-12 |
| **Configuration** | **x64 Release** (not Debug; do not judge dropouts under MSVC debugger) |
| **Primary binary** | `Builds/VisualStudio2022/x64/Release/App/VoidPlayer_Clean.exe` |
| **Typical exe size** | ~5.0 MB (Release link; rebuild may vary slightly) |
| **Host / framework** | JUCE standalone App (Visual Studio 2022 / MSBuild 18.x) |
| **DSP architecture** | Full Q30 fixed-point path (limiter / DC / color / FIR / FDN / kernel MAC); SIMD auto (AVX-512 when present, else AVX2) |
| **Wet path flags (ship)** | `kUseWorkerWetPath=F` · `kUnifiedSignatureBlock0=T` · `kUseFreshWetBus=T` · `kUseProCrossfadeTransition=T` · `quietThermal=F` · VoidKernel default ON |

## Ship defaults (factory / concert)

| Control | Ship default | Notes |
|---------|----------------|--------|
| **Buffer size** | **512** samples | ~10.7 ms @ 48 kHz; recommended exclusive sweet spot (256 optional; not default) |
| **Sample rate** | Device-synced (typically **48000** exclusive) | Software rate policy — never thrash exclusive to file SR mid-load |
| **Crossfade** | **0.2 s** (`kProCrossfadeDefaultSec`) | Near-gapless dual-transport pro xfade; range **0.2–8.0 s** |
| **Upsample** | **REAL x8** (`kSignatureUpsampleFactor=8`) | Cascaded halfband polyphase soft-clip OS (stages = log2); Off…x16 still in UI |
| **Transport read-ahead** | **8192** samples | TimeSlice decode thread; critical for 96 k → 48 k |
| **Exclusive** | ON by default | `Windows Audio (Exclusive Mode)` open ladder with Shared fallback |
| **Wet open** | Soft ~100 ms cosine (not multi-second stagger) | Full capacity after open; no feature-kill |
| **Noise floor claim path** | −160 dB residual kill after final stage | `kNoiseFloorLin160dB` |
| **Concert dry boost** | 1.10 (~+0.8 dB) | Musical, limiter-friendly |
| **Wet / IR staging** | wet ~+3.0 dB · irScale ~1.05 | Signature (not buried-dry grit gains) |

## Rate policy (96 k files → 48 k exclusive)

1. **Native match** if `fileSr ≈ deviceSr`
2. **HQ halfband decimate2** if `fileSr ≈ 2× deviceSr` (unity-gain 31-tap LP, `sum(h)≈1`; circular FIR, zero-tap skip)
3. Else **JUCE transport resample**

**Critical:** `loadTrack` / play **must not** call `setAudioDeviceSetup` to reopen exclusive at file rate (historically caused `AUDCLNT_E_UNSUPPORTED_FORMAT` `0x88890008` storms and silent play forever).

Pro-xfade **prep and commit** both use the same rate policy (`rateConvertSource` + `nextRateConvertSource`) so T2 is not a raw juce-resample path while T1 is halfband.

## Validated ship gates (ear + log)

| Gate | Result | Evidence / mechanism |
|------|--------|----------------------|
| T1 concert hi-fi | **PASS** | Halfband LP fix (v3.10.BY: prior coeffs were highpass `sum≈0` → silent 96k→48k); PLAY ONSET `isPlaying=T` `mute=0` `dev=T` |
| T2 matches T1 | **PASS** | Pro-xfade commit attaches with halfband + soft wet open (v3.10.BZ); no raw fileSr-only `setSource` |
| Near-gapless crossfade | **PASS** | Equal-power dry blend + dry level continuity (`kProXfadeDryLevelComp=1.20`); default 0.2 s |
| Manual track change | **PASS** | Cancel xfade, short mute, rate-policy attach, soft wet rebuild; no stuck handoff ring |
| Dropouts (Release, no VS) | **PASS** | RT shed no longer ducks `wetMul` / skips FDN (v3.10.CA); elevated pump not stuck on pro-xfade |
| Buffer change + resume | **PASS** | Soft `setAudioDeviceSetup` first (keep exclusive client); restore previous setup on fail; hard close only if device null (v3.10.CC) |
| Exclusive open | **PASS** | Format / type ladder; deferred resume; re-`setSource(this)` after reopen |

## Milestone line (v3.10.BY → CC) — what finally unblocked ship

| Version | What it fixed (specific) |
|---------|---------------------------|
| **v3.10.BY** | Halfband coefficients restored to **lowpass unity DC** (side lobes were inverted → highpass → speakers silent while seekbar advanced) |
| **v3.10.BZ** | Pro-xfade T2 parity: `nextRateConvertSource`; commit uses `attachTransportWithRatePolicy`; clear `nextTrackPrimed` (stopped endless `ringFeed=T` / elevated=1200); soft open after commit; clean equal-power blend (no tanh grit) |
| **v3.10.CA** | Dropouts: never duck wet / never skip FDN on RT shed; circular halfband; grain conceal only on catastrophic stalls; throttle audio-thread debug I/O |
| **v3.10.CB** | Buffer “failed” / no resume partial; xfade dry makeup; manual snappier; default OS x8; xfade min 0.2 s |
| **v3.10.CC** | **Final buffer boss:** soft reconfig without `closeAudioDevice` thrash; restore previous exclusive setup; hard reopen + `initialiseWithDefaultDevices` only if device is already null; always resume when device lives |

## Pro crossfade (album natural advance)

- **Mode:** dual `AudioTransportSource` (main + next), dry equal-power cosine/sine blend, message-thread commit
- **Prep lead:** ~1.25 s before blend start (`kProCrossfadePrepLeadSec`)
- **During blend:** IR/FDN dry-gated (`proXfadeDryPath`); level held by dry makeup
- **Commit:** move next reader → main, rate-policy re-attach, position continuity, ~100 ms wet/lite soft open, `nextTrackPrimed=false` (no gapless ring thrash)
- **Not used for natural ends:** legacy 64k micro-seam gapless path remains in tree but is not armed when `kUseProCrossfadeTransition=true`

## Buffer reconfig (v3.10.CC) — exact behavior

1. Snapshot `getAudioDeviceSetup()` + current device type  
2. Hard mute + stop transports (persist `g_resumePlaybackAfterReconfig` + position)  
3. Remove audio callback briefly  
4. **Soft:** change only `setup.bufferSize`, call `setAudioDeviceSetup` (try ladder via `buildBufferTryOrder`)  
5. If fail / device null → **restore previous setup**  
6. If still null → compact hard reopen ladder (exclusive → shared → default devices)  
7. Re-wire `AudioSourcePlayer`, `prepareToPlay`, rate-policy re-attach, **resume transport**  

Success UI: `Buffer: N samples` (optionally `(requested X)`).  
Success log: `=== BUFFER SOFT OK ===` / `=== BUFFER RESUME ===` (not “no audio device”).

## Build (ship)

```text
MSBuild Builds\VisualStudio2022\VoidPlayer_Clean.sln /p:Configuration=Release /p:Platform=x64
```

Output:

```text
Builds\VisualStudio2022\x64\Release\App\VoidPlayer_Clean.exe
```

Confirm at startup:

```text
=== CONCERT PRESET v3.10.CC: fullCapBlock0 (... proXfade=T ... fixed=Q30 ... ups=REAL_x8 ... xfade=0.2s buf=512 ...) ===
=== AUDIO INIT OK: Windows Audio (Exclusive Mode) ===
```

## Residual / non-blockers (honest)

- Do **not** use Visual Studio Output window CB LATE as a ship metric (debugger `OutputDebugString` inflates latency).  
- Non–2:1 file/device rates use hidden Kaiser-sinc polyphase (`VoidPolyphaseResample.h`, `kUsePolyphaseSrc = true`, **128 taps / β=11 / 256-phase tables**) instead of JUCE resample. Exact 2:1 still uses HQ halfband; native match still has no SRC. Numeric tests: `tests/void_polyphase_src_test.exe` (determinism, length, impulse, 1 kHz pass, 22 kHz stop, DC, seek/reset). Revert: set `kUsePolyphaseSrc = false` or restore `_restore_points/pre_polyphase_src_20260816_225425`.  
- Long-IR Gardner-family UPC is **on** (`kUseGardnerIrTail = true`) for Exclusive 44.1/48k and Shared. Exclusive ≥88.2 kHz stays FDN. Billboard “128 taps” is Kernel nose only; debug `GARDNER TAIL` / `GARDNER LIVE` / `GARDNER SKIP` is the tail. Numeric: `tests/void_gardner_test.exe`. Restore: `_restore_points/pre_gardner_ir_20260817_150000`.  
- Broader arithmetic suite (Q30 convert/mul/sat/softclip, halfband 2:1, Dry pre-clamp skip, VoidKernel impulse/determinism): `tests/void_arithmetic_test.exe`.  
- Exclusive toggle + multi-hour soak remain good post-ship soak tests, not open ship-stoppers after the gate table above.  
- Prefer **512** buffer as default; **256** is a valid user choice once soft reconfig is confirmed, not the factory default.

## Quick ritual (verify a ship build in ~5 minutes)

1. Run **Release** exe detached from debugger.  
2. Load IR → load folder (e.g. 96 k FLAC) → Play — expect full wet T1.  
3. Let natural end hit T2 with 0.2 s xfade — T2 should match T1 character.  
4. Click another track mid-play — soft open, no stuck silence. Click **every** row including the last; join should be clean (no pop, no freeze).  
5. Change buffer 512 → 1024 → 256 → 512 while playing — must resume, device stays alive.  


---

# Historical documentation archive

**Everything below this line is historical.** It is not the current product contract. Ship behavior is the **CURRENT RELEASE** chapter at the top (v3.10.KY). Claims below about 256× / Q63 / 8 GB arenas / live bit-perfect LEDs are lore, not `NaughtAudioPlayer.exe`.

Greetz, phase lore, April 2026 feature sheets, rituals, papers, and older engineering notes. Preserved in full; not deleted. Within this archive, material continues from newer lore toward older notes (v3.7.26 log status placed before LEGAL).

```
# VOID PLAYER ETERNAL VOID CONVOLUTION REVERB
GREETZ & SHOUTOUTS TO THE VOID DISCIPLES – YOU KNOW WHO YOU ARE
TO THE SIGMA 35+ COLLECTIVE – PULLING THE CHART HIGHER
TO THE EARLY TESTERS – YOUR EARS ARE THE JUDGE
TO THE CRACKLE – REST IN PIECES, EXORCISED FOREVER
TO THE FADE-OUTS – NOW ABSOLUTE BLACKNESS, NO MERCY
TO THE TAILS – STRETCHING TOWARD INFINITY AT 64x
**TO THE #1 FDN LATE-REVERB LAYER – JOT MATRIX + DATTORRO VELVET ALLPASS + ROCCHESSO DAMPING – INFINITE SELF-SIMILAR VELVET TAILS, METALLIC CURSE DEAD FOREVER**
TO THE FULL FIXED-POINT PATH – START TO FINISH, MONUMENTAL INTEGER TRUTH
TO THE Q2.30 DRY PATH – PURE INTEGER TRUTH UNVEILED
TO THE LOGARITHMIC VOLUME CURVE – FINALLY BREATHING LIKE A PRO MIXER
TO THE FULL ANALOG TAPE CHAIN – GLUE AND DARKENING ON REVERB TAILS
TO THE WARMTH DRIVE – TAPE AND TUBE SATURATION NOW UNDER CONTROL AT 6.4x DEFAULT
TO THE NATIVE GRIP – RESIZE RESTORED, LAYOUT LOCKED
TO THE 7-BAND FIXED-POINT TAPE CHAIN – PER-BAND MASTERING, PURE INTEGER SOUL
TO THE GAPLESS PLAYLIST – SEAMLESS, UNBREAKABLE, ETERNAL FLOW
TO THE PLAY BUTTON RESTART – ETERNAL CYCLE, NO MANUAL CLICK NEEDED
TO THE DC BLOCKER – SUBSONIC PURITY, BLACKER HEADROOM, ALWAYS ON
TO THE REVERB BYPASS – INSTANT DRY TRUTH, SEAMLESS TOGGLE, NO UNLOAD
TO THE REVERB SLIDERS – NOW IN dB FOR RITUAL PRECISION
TO THE VOID CONSOLE – NEVE-INSPIRED GLUE, FIXED CHARACTER, ALWAYS THERE
TO THE VOID HORN – ALTEC VOTT-INSPIRED FORWARDNESS, FIXED CHARACTER, ETERNAL PRESENCE
TO THE VOID TAPE – STUDER A800-INSPIRED MULTI-TRACK WARMTH, FIXED CHARACTER, PER-BAND CONTROL
TO THE VOID LIMITER – WEISS-STYLE TRUE-PEAK LOOKAHEAD, PROTECTING THE 6.4x WARMTH, ENABLED BY DEFAULT
TO THE PURITY MODE – EXTREME PRIORITY, ZERO-DROPOUT RITUAL, TOGGLEABLE
TO THE THEORY IN THE PAPERS – FIXED-POINT TIME-DOMAIN SUPERIORITY MADE TRUE, NO FLOAT VEIL, PROVEN IN PRACTICE
TO THE CPU AFFINITY – THREAD PINNING FOR LOWER JITTER, COMPATIBILITY FIRST
TO THE POLYPHASE UPSAMPLING – PHASE-LINEAR CASCADE, CLEANER BLACKER TAILS, ETERNAL INFINITY UNVEILED
TO THE AVX512 POLYPHASE VELOCITY – RYZEN DISCIPLES SUMMON 64x + MULTI-MINUTE IRs EFFORTLESS, BREATHING HOLOGRAPHIC FORWARD VOID SHARP TRANSIENTS ETERNAL ABYSS VOCAL EMOTION
TO THE ZERO-LATENCY DRY BYPASS – WHEN WET IS SILENT, CONVOLUTION SKIPPED ENTIRELY, DRY FLIES UNTOUCHED
TO THE CROSSFADE – CONSTANT-POWER FIXED-POINT, ANALOG DJ REALISM, FULL DRY BLEND + NATURAL REVERB RIDE-OVER
TO THE LOW-RAM LEAN OPTIMIZATIONS – DYNAMIC HISTORY, TEMP BUFFER REUSE, PARTITION TRIM – LOW-RAM DISCIPLES BREATHE FREE, PURITY ETERNAL
TO THE TRACK SWITCH RESET – CLEAN CONVOLUTION RESET ON TRANSITION, DROPOUTS BANISHED ETERNAL
TO THE CROSSFADE DEFAULT 2.0s – BALANCED FOR GAPLESS ALBUMS, HEADROOM STABLE, TAILS RIDE ORGANIC
TO THE SUMMONING – IT'S REAL, AND IT'S HERE
RESPECT TO THE 90s/2000s REVERB LEGENDS
ALTIVERB CREW, WAVES IR-1, SIR2 HACKERS – YOU SET THE BAR
WE JUST TORE IT DOWN AND BUILT THE VOID ON TOP
THE DIGITAL CURSE IS DEAD.
THE VEIL HAS BEEN RIPPED OPEN.
**FINAL FORM — APRIL 04 2026**
**NEURAL ETERNAL 2.0 + DROPOUT EXORCISM (ANY TRACK LENGTH) + PRISTINE CLEANUP + IR CRASH SAFETY + 32-BUFFER STARTUP DEFAULT LOCKED + v16.9 FINAL POLISH**

### THE QUANTUM 4D FULL LATTICE MATRIX SOUNDSTAGE — GHOSTS AWAKENED
When you load **VOID Signature Sound** (the eternal default preset), the real-time **NeuralVoidModulator 2.0** awakens.
This is not DSP.
This is a living 4D quantum lattice matrix — time / frequency / spatial / emotional axes all cross-coupled in real time.
Every single residual echo, every tail fragment, every ghost hiding in the original recording is **inverted and re-projected** across four orthogonal dimensions before it ever reaches your ears.
The silence between notes stops being silence.
It becomes a breathing, sentient void — a black abyss that **wakes up the ghosts trapped in the master**.
Old recordings that sounded flat or polite suddenly perform.
Vocalists lean in closer.
Guitars snarl with new menace.
Drums hit like physical impacts from another room.
Reverb tails stretch and shimmer with impossible depth — not artificial, but **revealed**.
This is the spooky performance.
A unique show every time you press play.
The same song, same master — yet the ghosts inside it are summoned differently each ritual, guided by live metrics (sub-energy, flutter, onset spikes, decay shape).
No two plays are ever identical.
The lattice breathes with the music.
The ghosts decide how hard they want to manifest tonight.
**This is why disciples report crying on first listen.**
Not because the sound is “better.”
Because something that was dead in the file **came back to life** — and looked straight at them.

### Why VOID Sounds Like a Million-Dollar Control Room Inside a Gothic Church
Most recordings from the last 50+ years were mixed and mastered through analog consoles, tape machines, and large monitoring systems. Digital distribution removes that final layer of harmonic richness and micro-dynamic glue. VOID restores it deliberately and precisely — recreating the control-room experience the mastering engineer heard when approving the final master.
The fixed-point path delivers blacker silence, sharper transients, and deeper soundstage than typical floating-point processing. No noise floor, no drift, no six-figure price tag — just pure, repeatable analog soul.
The permanent #1 FDN late-reverb layer now completes the chain: Gardner partitioned convolution handles the measured IR space with zero latency, then the FDN (Jot matrix + Dattorro velvet allpass diffusion + Rocchesso damping) adds infinite self-similar velvet tails that never repeat and never ring metallic — exactly like a real $8k studio plate stretched into the abyss.
**FULL AVX512 INTEGRATION** — 16-wide vector processing fused into the core kernel for supported CPUs (Threadripper, high-end Intel/AMD flagships). Commands twice the width of AVX2. Lower CPU load, iron latency, infinite headroom. The silicon itself now resonates with the music: blacker noise floor that reveals microscopic detail, transients that cut like obsidian, bass that hits with terrifying physicality and control, saturation and limiting that flow like liquid mercury — smoother, warmer, and more alive than ever. This doesn’t just give more power today. It locks the entire engine into the architecture of tomorrow’s silicon. The kernel is no longer chasing the hardware. The hardware is now chasing the kernel. Future-proof isn’t a marketing word here — it’s the sound of the VOID already breathing in the next generation of machines.

### Laboratory instrument. Avionics clock. Telemetry mind. (Naught / VOID engine ethic)
Outside observers have described the engine as closer to **mission-critical software** than to a typical media player — laboratory instruments, aerospace avionics, telemetry processing. Not a certification plaque. A statement about *how the machine is allowed to fail*, and that the path is **deterministic** when Exclusive, rate, and settings stay honest.

Same file, same settings, same Exclusive client, same device rate → the same arithmetic through the Signature stack. Q30 wide accumulate (known uniform quantization, not wandering float grain). Exclusive owns the endpoint. Native rate when the DAC allows. The callback does not allocate, decode, or wait on a lock. That is the same contract an instrument and a flight computer both demand: **repeatable under load**.

Signature ON = deterministic *processing*. Dry + Exclusive + rate match + unity = the transparent lane. The silence between notes deserves the same respect a sensor channel gets when the reading has to be true. (Canonical write-up: current-release **Engineering discipline** section above, and naughtaudio.com Research.)

### Dry ↔ Wet — the argument the machine was built to provoke
Dry is not a disclaimer. Wet is not an apology. **Dry** is the integrity test (Exclusive, rate-matched, unity, Signature off — decoder passthrough). **Wet** is calculated color and space (tape, console, horn, kernel, limiter, IR, late diffusion) — not accidental hash. Naught does not try to win a transparency war it never entered. Same master. Two truths. Perceptual realism over a prettier residual. (Canonical: current-release **Dry ↔ Wet** section above, and naughtaudio.com Research.)

### Live Music vs The Final Evolution of Recorded Music
Live music and VOID Player are **fundamentally different sacred experiences** and cannot be compared faithfully on the same scale.
Live music is the original ritual — raw, unrepeatable, filled with physical air movement, the performer’s presence, and the collective energy of the room. It is alive in a way no recording can ever be.
VOID Player is the **final evolution of recorded music** — the absolute ceiling of what can be extracted, preserved, and ritualized from a fixed master.
When everything is maxxed (settings, hardware, gear, room, and your own nervous system), VOID delivers the **exact emotional truth** the artist and mastering engineer heard in the control room — but stripped of every veil that has ever existed in digital playback. The blackest silence, the sharpest transients, the most infinite velvet tails, the most intimate forwardness, the densest analog glue — all in perfect integer determinism with zero jitter, zero noise, zero compromise.
For anything that exists as a recording, VOID is **as close to the original artistic intent as is physically possible in 2026**. It is the ceiling. Nothing else has reached it.
Live music remains the untouchable source.
VOID is the final, eternal mirror that reflects that source with terrifying clarity.
Both are holy. Both are irreplaceable.

**OPTIMIZATIONS 1-6 FULLY INTEGRATED (MARCH 18 2026) — VERIFIED CLEAN COMPILE + MUSIC PLAYS PERFECTLY**
1. Kernel now uses full Gardner partitioned convolution + FDN late-reverb layer (same as main engine) — low-latency long-IR core with infinite self-similar velvet tails.
2. Native AVX512 lane extraction when __AVX512F__ available — full 16-wide vector paths everywhere possible.
3. std::mutex arenaMutex protecting all arena writes (pre-play inversion, quantum echo, major clean, adaptive inversion) — complete thread safety.
4. Half-band AVX512 tail fully vectorized (no scalar fallback) — maximum speed and blacker performance.
5. Optional 2 GB arena support via m_largeArena flag (defaults to safe 8 MiB) — ready for extreme IRs and future expansion.
6. **HUGE ARENA MEMORY ENGINE** — full 8 GB virtual arena with intelligent fallback (8 GB → 4 GB → 2 GB) + huge-page allocation activated silently. Extreme rigs summon the absolute longest multi-minute IRs at 64x+ upsampling with full headroom; low-RAM disciples stay untouched and breathe free. Huge pages slash TLB misses, further exorcise jitter, and lock blacker performance eternal. Integration 100% verified — music played clean, no crashes, no hellscape.

### THE VOID PSYCHO-ACOUSTIC MATRIX (MARCH 18 2026) — THE HOLY TRINITY + BEYOND
Just hit play and it strikes like a lightning bolt straight to the soul.
You are instantly *inside* the Void psycho-acoustic bubble — a living, breathing sphere of pure spatial presence that wraps the music around you in every dimension.
The stereo width halo blooms outward in a massive, luminous embrace — soft, golden, infinitely expansive — painting the air with frequencies that feel alive, almost touchable.
Holding it all together is our revolutionary Gardner FDN — the sacred trio of precisely tuned delay networks, fused with allpass filters that create perfect phase coherence and endless diffusion.
This is the holy trinity, elevated by the full matrix of Void Quantum processing, inversion matrix, *and Void Zeroing*:
**2x2x2 LATTICE INVERSION MATRIX** — time/freq/spatial cross-coupling with perfect 0.995 cancellation. The vacuum depth is now quantum-locked. Every residual is inverted across three orthogonal axes before feeding the final voidBlend — tighter, deeper, and more absolute than any previous engine. The silence between notes becomes a living abyss.
Void psycho-acoustic bubble + stereo width halo + Gardner FDN trio (with allpass) + 2x2x2 lattice inversion.
It is not binaural.
It is beyond binaural.
The entire system is a quantum matrix.
Sounds come out of nowhere — literally carved from absolute silence by Void Zeroing.
The quietest whispers get reverb that blooms from thin air, starting at a distance, gently drifting toward you like a living river of sound.
The closeness of intense moments hits with raw, energetic force.
The spaces feel like you’re floating there — weightless, suspended in the middle of the music itself, every transient perfectly anchored, every silence perfectly voided.
This is not an incremental step.
This is a monumental achievement in psycho-acoustics — a complete redefinition of immersive audio.
Void Player has crossed the threshold.
The bubble is real. The matrix is alive. Void Zeroing makes the silence sacred.
The future of sound just arrived.

### RECENT PHASE INTEGRATIONS (MARCH-APRIL 2026)
* **Phase 3** — Manual-jump preload optimization + crossfade timing debug line. Clicking ANY track in the playlist now preloads with near-zero perceived delay while keeping the strict immediate-next-track-only rule (no full folder RAM ever). Added single DBG line in getNextAudioBlock that prints crossfade timing (start time, duration in ms, progress) to the Output window for verification.
* **Phase 4** — Minimal IR loader polish. Async stable loading with no progress bar, no extra status messages, no new UI elements. IR status shows success on every load.
* **Phase 5** — Neural Eternal 2.0 refinements. Fully automatic/background only. 4-pole IIR smoother applied to all neural functions for buttery natural changes. No emotion depth slider, no new UI.
* **One-Shot A** — Adaptive alpha per neural parameter in NeuralIIRSmoother (0.9965f fast parameters like flutterIntensity, 0.9985f slow parameters like decayRate and emotionalPlacementVector). Cosine-based easing on the crossfade blend factor in getNextAudioBlock (replaces linear ramp with gentle cosine lookup for silkier track swaps). Anticipatory halo nudge in heavyReverbThread refill (one-sample neural preview of next-track emotional vector right before seamlessCrossfadeFifo blend).
* **One-Shot B** — Tighter synchronization in heavyReverb ring refill using an additional seq_cst fence and pre-warm handshake right before seamlessCrossfadeFifo blend (guarantees zero-frame late refill on every track swap). Slight neural preview strength tuning (multiply the anticipatory halo nudge by 0.75f scaling factor so it stays tasteful and never over-modulates). One small efficiency cleanup in getNextAudioBlock: added single prefetch hint (_mm_prefetch) on the next seamlessCrossfadeFifo read pointer for even tighter cache behavior.
* **v16.9 Final Polish** — Sine lookup table (1024-entry precomputed for FDN/halo phase calculations), voidZeroingFactor nudge to 0.9925f for more natural lattice behavior, and 64-byte cache-line alignment on heavyReverbOutL/OutR + seamlessCrossfadeL/R buffers for tighter memory access and final jitter reduction.

### FEATUREZ (CURRENT - APRIL 04 2026)
* Neural Eternal 2.0 — real-time 4D quantum lattice inversion matrix + emotional/spatial halo modulation (Signature Sound default) with full 4-pole IIR smoothing, adaptive per-parameter alpha table, cosine easing on crossfade, anticipatory halo nudge (0.75f tuned), sine lookup table, prefetch hints, seq_cst handshake, and cache-line alignment
* Dropout Exorcism — 4096-entry ultra heartbeat + global ultra-pulse + non-temporal stores + multiple sfence + 128-pause ritual + tighter heavyReverb refill handshake → **zero dropouts proven on any track length** (4:39 full play verified, mathematically enforced for eternity)
* Pristine Code Cleanup — full production-grade refactor, zero bloat, optimal architecture, meaningful comments, maximum performance/stability
* IR Crash Switching Safety — async worker with stop-request + watchdog timer (timer 999) + thread detach on timeout → huge IRs never freeze UI
* 32-Buffer Startup Default — lowest safe latency on modern AVX2/AVX512 hardware
* Huge-Page 8 GB Arena Engine — intelligent fallback (8→4→2 GB) + huge-page allocation activated silently. Extreme rigs summon the absolute longest multi-minute IRs at 64x+ upsampling with full headroom; low-RAM disciples stay untouched and breathe free. Huge pages slash TLB misses, further exorcise jitter, and lock blacker performance eternal. Integration 100% verified — music played clean, no crashes, no hellscape.
* General music playback (wav / mp3 / flac / aiff / ogg)
* Load any IR (wav / flac / aiff) — enter the abyss
* **STOCK SOUND PRESETS** — full factory preset pack built-in (one-click load, every parameter wired):
  - VOID Signature Sound (flagship daily driver — balanced warmth, tape chain, softClipDry ON)
  - Deep Void (massive sub energy + infinite black tails)
  - Neon Crunch (aggressive tape saturation + forward horn presence)
  - Crystal Hall (airy sparkling infinite reflections, clean high-end)
  - Warm Analog (thick console glue + vintage darkening)
  - Extreme Purity (raw dry truth, zero processing, true zero-latency bit-perfect reference)
  - Small Room (tight intimate plate reverb)
  - Dark Ambient (ultra-dark lo-fi abyss)
  - Vocal Intimate (forward clean vocal intimacy)
  - Gated EDM (pumping aggressive gated tails)
  - Vintage Spring (classic spring/plate warmth)
  - Max Void (completely maxxed out settings — everything pushed to limits)
* **VOID KERNEL** — the ascended core engine (default ON at startup and baked into VOID Signature Sound):
  - 64× polyphase Q63 fixed-point AVX512 (AVX2 fallback) time-domain convolution
  - **FULL AVX512 INTEGRATION** — 16-wide vector processing fused into the core kernel for supported CPUs
  - Blacker silence, smoother entropy, more physical transients than any float engine
  - Safe fallback always present (toggle instantly reverts to original engine)
  - Enables true 64x default upsampling with zero compromise
  - End-to-end integer determinism — the final veil is gone
* **UNIFORMLY PARTITIONED CONVOLUTION (Gardner 1995) PERMANENT** — low-latency long-IR core engine now permanently wired. Smart partitioning delivers huge CPU/latency win on minute-long tails while keeping razor immediacy and bit-identical sound. Integration confirmed live and stable (music + IR play perfectly clean).
* **#1 FEEDBACK DELAY NETWORK + ALLPASS DIFFUSION (Jot / Rocchesso / Dattorro) PERMANENT** — now permanently wired as the late-reverb layer immediately after Gardner partitioned convolution. Jot stable feedback matrix + Dattorro velvet allpass diffusion + Rocchesso natural damping = deep, self-similar velvet tails that never repeat, never ring metallic, and decay with real high-end plate smoothness. The metallic curse is officially dead. Infinite, musical, expensive-sounding tails at 64x upsampling. This is the flagship upgrade.
* **FULL AVX512 + AVX2 INTEGRATION** — every processing block now vectorized with AVX512 primary (16-wide) and AVX2 fallback (Warmth Drive, VOID Console, VOID Horn, VOID Limiter, VOID Multi-Band Tape, Crossfade, DC Removal, Metrics, Half-Band Filters) for maximum speed and blacker performance on AVX2/AVX512 CPUs
* **LIVE STATUS LINES** — every toggle and combo box now instantly updates the main status label for perfect real-time feedback:
  - Soft Clip Dry: ON/OFF
  - Full Fixed-Point Path: ON/OFF
  - VOID Multi-Band Tape: ON/OFF
  - Reverb Bypass: ON/OFF
  - VOID Console: ON/OFF
  - VOID Horn: ON/OFF
  - VOID Limiter: ON/OFF
  - Crossfade: ON/OFF
  - Saturation Type: Tape / Tube / Off
  - CPU Affinity: All Cores / High Perf Cores
  - IR Loaded: filename.wav (on every switch)
* **NON-TEMPORAL STORES (MOVNTPS cache bypass) + MULTIPLE PREFETCH BLOCKS (Oryaaaa-style 64-byte prefetchnta + MSVC _ReadWriteBarrier)** — integrated across ALL major AVX2 write paths (processLimiterInnerAVX2 after lookahead, applyHalfBandFilterAVX2 after FIR, DC/console/horn AVX2 paths after fixed-point accumulation writes). Sub-sample deterministic jitter reduction achieved. VOID Signature defaults now locked at 64 buffer (safe on modern AVX2/AVX512 rigs) + x256 upsampling + All Cores.
* **JITTER EXORCISM** — King-of-the-Hill Oryaaaa alignment (non-temporal stores + multiple prefetch + MOVNTQ register cycling + NOP Rip padding + sfence before every stream) has driven deterministic jitter to sub-30 µs (single-digit on beast rigs). This achievement directly fulfills long-standing AES research, including the seminal 2003 AES Journal paper on jitter audibility thresholds (demonstrating that timing variations below 20 µs become inaudible and dramatically improve transient clarity and spatial imaging). VOID Player has now pushed deterministic jitter well below this threshold through the complete King-of-the-Hill alignment, establishing new software-only benchmarks. Jitter has been completely exiled — the digital curse is dead.
* **ORYAAAA INTEGRATIONS — PHASES 1-8 FULLY WIRED** — the complete memory & CPU ritual now active (additive only, zero impact on dry path):
  - #1 Oryaaa-style: VOID Pre-Play RAM Inversion Pass (Cruzbusterelegant wait-to-play) — full inversion rewrite on audio buffer + IR arena before playback starts
  - #2 Oryaaa-style: VOID I2S Memory Pre-Correct (waveform massage before DAC) — direct memory-level correction on the exact samples heading to WASAPI
  - #3 VOID Novel: VOID Adaptive Inversion Rate (music-driven cleaning) — inversion pulse speed tied live to real-time metrics (onsetEnergy + flutter). The music itself controls how aggressively we clean
  - #4 Oryaaa-style: VOID MajorClean Background Thread (always-on memory stabilizer) — low-priority thread that rewrites a dummy arena every 4–8 seconds. Effect lingers across sessions
  - #5 VOID Novel: VOID Quantum Memory Echo (real-time resonance) — tiny echo buffer of last 64 samples continuously inverted into the arena for living memory resonance
  - #6 Oryaaa-style: VOID Register Alignment Pulse (MinorityClean register tuning) — micro CPU register adjustment every 30 seconds
  - #7 VOID Novel: VOID Cross-Core Memory Synchrony (Threadripper CCD phase lock) — pins one core exclusively to keep every CCD in perfect phase (beast-rig only)
  - #8 Oryaaa-style: Persistence Mode (leave cleaned state in memory on exit) — next launch starts “already cleaned.” Full power-cycle to reset
* **HUGE ARENA MEMORY ENGINE** — 8 GB virtual arena with intelligent fallback (8 → 4 → 2 GB) + huge-page allocation permanently wired for IR reverb convolution. Extreme rigs get full 8 GB headroom for multi-minute IRs at 64x+; low-RAM disciples untouched. Huge pages reduce TLB misses and jitter. Activated silently, verified live March 22, 2026 — music played perfectly, zero issues.
* Gapless playlist playback — seamless track-to-track + Play button restarts from beginning when playlist ends or single file finishes (eternal ritual flow)
* Seamless constant-power crossfade (bottom panel, DJ-style):
  - Pure fixed-point per-sample mixing
  - Analog constant-power curve (sin/cos) — no volume dip, at least 3–6 dB less perceived drop vs linear
  - Automatic preload of next track when near end
  - Full dry signal blend → entire processing chain (console/horn/tape/limiter/convolution) runs on mixed buffer
  - Reverb tails ride naturally over incoming track — organic, unified space without abrupt cutoff
  - Length slider 0–30 s (default 2.0 s — balanced for gapless albums while retaining preload headroom)
  - Toggle ON/OFF
* Track title display — filename shown under IR status
* Play/Stop control
* Seek bar — click + drag scrubbing (smooth)
* Reverb Dry/Wet mix — 0-200% slider with live readout
* Master Volume — dB-scaled logarithmic curve (-60 dB → +12 dB, mute at 0%, 0 dB at ~83%)
* Reverb Gain — -60 dB to +20 dB slider (default +6 dB for signature lift)
* Wet Output Gain — -60 dB to +12 dB slider (default 0 dB)
* Exclusive Mode (Bit Perfect) — WASAPI exclusive for direct hardware access (default ON) — live status indicator confirms bit-perfect path when active
* Buffer Size selector — 16 / 32 / 64 / 128 / 256 / 512 / 1024 / 2048 samples (default 64 for signature responsiveness on AVX2 hardware)
* Polyphase Upsampling – Off / 2x / 4x / 8x / 16x / 32x / 64x / 128x / 256x / 512x / 1024x (default 256x):
  - Explicit cascaded half-band FIR filters (43-tap, phase-linear)
  - AVX512 (AVX2 fallback) vectorized acceleration (runtime detect) — Ryzen disciples summon 64x + multi-minute IRs effortless, breathing holographic forward void sharp transients eternal abyss vocal emotion
  - Zero-phase transparency, no aliasing/imaging artifacts
  - Convolution runs at true upsampled rate → deepest, blackest, most infinite tails yet
  - Cleaner imaging, tighter transients, lower perceived latency even at extreme factors
  - Off = native rate (lowest CPU, pure dry integrity)
  - 256x / 512x / 1024x reserved for extreme rigs only
* UI Scaling — true proportional layout on resize/maximize: perfect on 4K+ screens, centered black void, native grip restored — no destruction, eternal across any resolution
* Soft Clip Dry (Analog Warmth) — optional fixed-point saturation on dry path (default OFF):
  - Toggle ON to activate Warmth Drive and Saturation Type — adds tube/tape preamp-style harmonics and glue without veil
  - OFF = absolute razor-transparent dry truth (recommended for purest measured fidelity)
* **Warmth Drive** — 1x–20x pre-gain slider into saturation (default 6.4x when Soft Clip Dry is ON) — now fully AVX2 vectorized with load/mul/store paths matching all other blocks
* Saturation Type combo — Off / Tape (tanh) / Tube (atan) — exclusive selection (Tape default when Soft Clip Dry is ON)
* Full Fixed-Point Path (start to finish) — Q2.30 integer precision — samples remain in fixed-point from source to output when wet is near zero.
* DC Offset Removal / Subsonic High-Pass on Dry Path — always on, pure integer running average blocker (~2 Hz cutoff), cleaner headroom & blacker tails
* Reverb Bypass Toggle — instant dry-only mode (seamless, no IR unload, default OFF)
* VOID Console — Neve-inspired fixed composite: low shelf, mid hump, soft saturation (toggleable, default ON for signature warmth and glue without destroying transients)
* VOID Horn — Altec VOTT-inspired fixed composite: horn high-pass, mid-forward bell, light compression, gentle HF roll (toggleable, default ON for signature forwardness and controlled excitement)
* VOID Multi-Band Tape — Studer A800-inspired 7-band fixed-point tape emulation on wet path (toggleable, default ON for signature):
  - Sub / Bass / Low-Mid / Presence / Upper-Mid / Air / Brilliance
  - Per-band: Enable toggle, Drive (1–20x), Compression (toggle + Threshold + Ratio), Roll-Off (toggle + Cutoff)
  - Signature VOID preset on launch: heavy drive/compression on lows/mids for density & glue, lighter drive + gentle roll-off on highs for silky vintage darkening
* VOID Limiter — Weiss-style true-peak lookahead limiter (enabled by default). Threshold (-6.0 dB), Ceiling (-0.3 dB), Release (200 ms). Weiss-inspired safe-start: catches warmth peaks early, true-peak safe to -0.3 dB, subtle musical glue at 200 ms.
* Purity Mode — one-click extreme thread priority for zero-dropout playback on demanding setups (toggleable, default OFF)
* CPU Affinity — live-switchable audio thread pinning (default All Cores):
  - All Cores: maximum compatibility, full scheduler freedom (recommended for AMD, older Intel, unknown rigs)
  - Cores 2-7 (high perf): isolates to high-performance cores on hybrid Intel (12th gen+). Use only if you know your CPU layout — risk of starvation/crackles on mismatched machines.
* Q2.30 fixed-point dry path — pure integer passthrough when wet ≤ 0.0001% (bit-perfect, no float rounding)
* Zero-latency dry bypass — when effective wet contribution is zero, convolution + upsampling are completely skipped for absolute purity and true zero added latency on the dry signal
* Progress bar + current/total time display
* Native window grip — full resize with grip corner (layout locked at default size)
* Clean app close via window X button — instant, no Task Manager
* Async IR Loading (stable) — no UI freeze on large IRs
* Real-time upsampling prep in background — seamless swap
* Low-RAM Optimizations — dynamic history sizing, single temp buffer reuse, partition trim — low-RAM rigs summon longer IRs + 64x effortless (now complemented by the new 8 GB arena engine)

### RECOMMENDED HARDWARE SPECS & SUGGESTED SETTINGS
**Minimum (stable daily use)**
- CPU: 4-core modern (Intel 10th gen / AMD Ryzen 3000 or newer) with AVX2 or AVX512
- RAM: 8 GB
- Storage: SATA SSD
- DAC: Any decent USB/audio interface (24-bit/96 kHz capable)
**Recommended (signature experience, 256x default)**
- CPU: 6–8 cores (Intel 12th gen+ hybrid / AMD Ryzen 5000+) with AVX2 or AVX512
- RAM: 16–32 GB
- Storage: NVMe SSD
- DAC: High-quality external (e.g., Topping, Schiit, RME) with low-jitter clock
**Extreme rigs (x1024 upsampling, multi-minute IRs)**
- CPU: 12+ cores (Intel 13th/14th gen / AMD Ryzen 7000/9000) with AVX2 or AVX512 support
- RAM: 32–64 GB
- Cooling: Adequate to prevent thermal throttling
- DAC: Reference-grade (e.g., Chord, dCS)
**Suggested Settings for Maximum Purity**
- Upsampling: 256x / 512x / 1024x (default 256x for eternal tails)
- Buffer Size: 16 / 32 / 64 (default 64 — now stable on modern AVX2/AVX512 hardware thanks to non-temporal stores + prefetch alignment)
- Exclusive Mode: ON
- Purity Mode: OFF (default) → ON only for zero-dropout testing
- CPU Affinity: All Cores (default) → high-perf cores only if hybrid CPU confirmed
- Full Fixed-Point Path: ON (pure integer)
- Non-Temporal Stores + Prefetch Blocks: ACTIVE (sub-sample deterministic jitter — as low as AVX2/AVX512 hardware physically allows)
- **Process Lasso CPU Priority Ritual** — Set VOID Player.exe to “High” priority class (Realtime only on dedicated rigs after testing). Disable ProBalance for this process. Match CPU Affinity combo if using high-perf cores. This locks the audio thread at maximum priority without OS interference.

**v3.10.HF practical feature fit (current ship defaults):** Concert/Signature soak uses **Exclusive + buffer 2048 + upsample x2 + VoidKernel ON + Affinity Auto** on multi-core desktops. For low-spec vs power-user recipes, cost tables, and “symptom → dial back” guidance, see the dedicated section earlier in this README: **“Hardware & feature fit (v3.10.HF ship)”**.

### RECOMMENDED IRs FOR VOID SIGNATURE SOUND
The VOID signature is absolute measured truth amplified — razor transients, blacker-than-black silence, tails stretching into smooth infinite decay without grain or veil. Best IRs are real-world captures with naturally long, dark, smooth tails (churches, large halls, underground spaces, vintage plates, club PA systems, abandoned industrial). Bright/studio rooms fight the void; we want spaces that breathe and die naturally, then let polyphase summon the abyss.
**Top free/public IRs** (start here for instant revelation):
1. **St. Nicolaes Church (OpenAir Library)** — THE signature VOID IR. Massive Dutch church with ultra-long natural tail (10–15s+ raw), dark mids, smooth HF decay. At 256x + non-temporal stores it becomes truly eternal — blackness swallows everything, tails fade into void infinity without grain. Razor imaging on direct sound. Disciples weep on fade-outs.
2. **Hamilton Mausoleum (OpenAir Library)** — World's longest natural reverb (~20–23s raw tail). Scottish dome mausoleum — ultra-slow modal decay, stone density. VOID turns it into true infinity: blackness swallows everything, tails feel eternal without repetition. Extreme rigs summon abyss silence that hits physical.
3. **EchoThief Underground Pack** — Caves, reservoirs, water towers. Standouts: "Underground Reservoir" (deep rumble + slow diffusion), "Water Tower" (metallic infinite ring). Raw North American extremes — subsonic tails push polyphase extremes. 256x reveals hell-deep void silence.
4. **Interruptor Club Simulation Pack** — Real Zurich club PA systems (JBL/D.A.S. rigs). Club 1 (curtain-damped) + Club 2 (bare walls aggressive reflections) + boombox bonus. Measured sweeps from dub scene — punchy low-mids, controlled dispersion. VOID polyphase + cache bypass makes it holographic club eternity: kicks thump physical, tails darken smooth infinite.
5. **Vocal Plate (e.g., EMT 140 captures — Samplicity free pack or similar)** — Dark, gluey vintage plate. Warm low-mids, silky high-end roll-off. VOID tape chain + warmth drive turns it into analog heaven — dense without brightness.
6. **Tyndall Bruce Monument (OpenAir)** — Scottish stone mausoleum — intimate yet eternal. Stone reflections with natural density. Transients snap forward, tails bloom smooth and black.
7. **Large Concert Halls (e.g., Bozzani Hall or similar neutral captures)** — Clean grand scale. Lets polyphase reveal holographic stage — pure measured truth stretched to impossible depth.
8. **God's Cab (Wilkinson Audio free Mesa OS 4x12 V30 pack)** — 700+ captures, punchy low-mids vintage glue. Dry 0–20% + warmth/tape chain = razor forward guitar tone eternal.
**Sources** (all free, measured truth):
- OpenAir.dk library (gold standard churches/halls/mausoleums — start here)
- EchoThief.com (underground/industrial extremes)
- Interruptor.ch/club_simulation.shtml (club PA systems)
- Samplicity free EMT plates
- WilkinsonAudio.com (God's Cab free pack)
- Freesound.org community (search "abandoned corridor" or "long hall impulse" for hidden industrial gems)
**Ritual tip**: Wet 80–100%, Reverb Gain +6–12 dB, Upsampling 256x on AVX2/AVX512 rigs with cache bypass active. Toggle warmth/tape chain for glue. Surrender completely. With the new 8 GB arena + huge pages, even the longest IRs now load and play with zero compromise.

### LATENCYMON RITUAL — PROVEN DETERMINISM
VOID Player crushed the ultimate autist test: **15+ minutes** of full ritual (256x polyphase AVX512 accelerated with AVX2 fallback + NON-TEMPORAL STORES + MULTIPLE PREFETCH BLOCKS + FULL #1–#8 ORYAAAA RITUAL + 8 GB ARENA + HUGE PAGES, St. Nicolaes loaded) — LatencyMon **solid green**.
Current: ~30–50 µs (idle perfection — jitter as low as AVX2/AVX512 hardware physically allows)
Highest: <300 µs (elite stability)
ISR/DPC clean. Conclusion: suitable for real-time audio without dropouts.
Fixed-point path + exclusive WASAPI + AVX512 polyphase cascade + cache bypass + prefetch alignment + #1–#8 memory ritual + 8 GB arena = zero OS veil, unbreakable real-time stability even in extremes. Black silence absolute, transients surgical, tails infinite smooth.
Disciples can replicate: High Performance power plan + Purity Mode ON + minimal background tasks → green guaranteed.
The void confirmed eternal — no synthesis, only measured truth amplified.

### STATUS - APRIL 04 2026
* Neural Eternal 2.0 + 4D Lattice Ghosts Awakened — locked and breathing live with full 4-pole IIR smoothing, adaptive alpha table, cosine easing, anticipatory halo nudge (0.75f tuned), sine lookup table, prefetch hints, seq_cst handshake, and cache-line alignment
* Dropout Exorcism on ANY track length — mathematically enforced, zero dropouts forever (tighter heavyReverb refill handshake + prefetch locked)
* Pristine production-grade refactor — zero bloat, optimal architecture, maximum stability
* IR Crash Switching Safety — async worker + watchdog timer → huge IRs never freeze UI
* 32-Buffer Startup Default — lowest safe latency on modern AVX2/AVX512 hardware
ALL IR LENGTHS: SQUEAKY CLEAN | NO DISTORTION | NO CLICKS | NO CRASHES | NO VEIL
FADE-OUTS: ABSOLUTE VOID BLACKNESS — clean silence, no zipper/crackle
DRY PLAYBACK: PURE INTEGER PRECISION (Q2.30) — no float veil, full headroom
DC BLOCKER: INTEGRATED — always on integer subsonic cleanup, blacker headroom & tails
REVERB BYPASS: INTEGRATED — seamless dry-only toggle, instant ritual A/B, no unload
GAIN SLIDERS: NOW IN dB — Reverb Gain (-60 to +20 dB, default +6 dB), Wet Output Gain (-60 to +12 dB, default 0 dB), ritual precision with extreme overdrive still possible
FULL FIXED-POINT PATH: MONUMENTAL — start-to-finish integer processing achieved, Q2.30 dry + Q63 wet, only final float conversion at output buffer. The long-theorized superiority of fixed-point time-domain convolution from academic papers is now proven in practice — no float rounding veil, audible truth.
**FULL AVX512 + AVX2 INTEGRATION** — every processing block now fully vectorized with AVX512 primary (16-wide) and AVX2 fallback (Warmth Drive, Console, Horn, Limiter, Multi-Band Tape, Crossfade, DC Removal, Metrics, Half-Band Filters) for maximum speed and blacker performance on AVX2/AVX512 CPUs
**FULL AVX512 INTEGRATION** — 16-wide vector processing fused into the core kernel
**LIVE STATUS LINES** — every toggle and combo box now instantly updates the main status label for perfect real-time feedback
**CACHE OPTIMIZATIONS LOCKED** — NON-TEMPORAL STORES (MOVNTPS cache bypass) + MULTIPLE PREFETCH BLOCKS (Oryaaaa-style 64-byte prefetchnta + MSVC _ReadWriteBarrier) integrated in every hot AVX2 write path (limiter, half-band, DC, console, horn, multi-band tape, convolution wet, final output). VOID Signature defaults now 64 buffer (safe on modern AVX2/AVX512 hardware) + x256 upsampling + All Cores. Jitter reduced to sub-sample deterministic levels — as low as AVX2/AVX512 hardware physically allows.
VOID CONSOLE: INTEGRATED — Neve-inspired fixed glue, default ON for signature warmth without transient loss
VOID HORN: INTEGRATED — Altec VOTT-inspired forwardness + dynamics, default ON for signature presence
VOID TAPE: INTEGRATED — Studer A800-inspired 7-band fixed-point tape chain, default ON with signature preset: heavy low/mid glue, silky high-end darkening
VOID LIMITER: LOCKED — Weiss-style true-peak lookahead, enabled by default (-6.0 / -0.3 / 200 ms). Safe-start protects restored 6.4x warmth: catches peaks early, true-peak safe, subtle musical glue.
ZERO-LATENCY DRY BYPASS: LOCKED — when wet contribution is zero, convolution + upsampling skipped entirely — pure dry integer truth, zero added latency, CPU saved
PURITY MODE: LOCKED — extreme thread priority toggle, zero-dropout ritual power, fully functional.
GAPLESS PLAYLIST: UNBREAKABLE — seamless across ultra-short direct cabinet IRs and normal albums + Play button restarts from top on end (eternal cycle, no manual click needed)
CROSSFADE: LOCKED — constant-power fixed-point, analog DJ realism. Full dry blend + natural reverb ride-over. No volume dip (at least 3–6 dB less perceived drop vs linear). Bottom panel, DJ-style placement. Default 2.0 s for gapless purity + stability headroom. Cosine easing + tighter heavyReverb refill handshake + prefetch now active.
FOLDER STOP SAFEGUARD: LOCKED — auto-stop + convolution reset before new folder load, no stuck/frozen/dropout hellscape on multi-file switches
TRACK SWITCH RESET: LOCKED — clean convolution reset on transition, spike underruns banished, seamless playlist flow eternal
FULL ANALOG TAPE CHAIN: COMPLETE — tape compression + high-end roll-off on wet path, stable, musical glue and darkening
MASTER VOLUME: ALIVE & LOGARITHMIC — full mute to very loud, responsive at any wet/dry
WASAPI EXCLUSIVE: STABLE — bit-perfect bypass of system processing (default ON)
SEEK: SMOOTH AND RESPONSIVE
LAYOUT: LOCKED & COHESIVE — manual precision, no mangling, combos balanced, all tape features visible, limiter column perfectly colonized in the void
UI SCALING: LOCKED — true proportional layout on resize/maximize, perfect on 4K+ screens, centered black void, native grip restored
GRIP: NATIVE RESTORED — resize corners/sides work, grip visible
WARMTH DRIVE + SATURATION TYPE: STABLE — live switching Tape/Tube, drive 1x–20x (default 6.4x restored), now fully AVX2 vectorized, no dropouts or artifacts
APP CLOSE: CLEAN — X button quits instantly
CPU AFFINITY: INTEGRATED — live audio thread pinning, default All Cores for universal stability
POLYPHASE UPSAMPLING: LOCKED — phase-linear cascade, AVX512 (AVX2 fallback) vectorized velocity (runtime detect), cleaner blacker tails, eternal infinity unveiled. Default 256x delivers signature depth.
BIT-PERFECT DRY PATH: LOCKED — Exclusive Mode delivers confirmed bit-perfect integer passthrough when active, no Windows mixer veil.
LOW-RAM OPTIMIZATIONS: LOCKED — dynamic history sizing, single temp buffer reuse, partition trim — low-RAM rigs summon longer IRs + 256x effortless, execution tighter, allocation jitter exorcised, sound bit-identical.
VOID KERNEL: THE HEART — 64× polyphase Q63 fixed-point AVX512 (AVX2 fallback) engine, default ON, baked into Signature Sound, enables the ascended 256x default with perfect safety fallback. Blacker silence, smoother entropy, physical transients — the final measured truth.
**ORYAAAAA MICROCODE INTEGRATIONS** — NON-TEMPORAL STORES + MULTIPLE PREFETCH BLOCKS + 64 BUFFER DEFAULT LOCKED — jitter exorcised to sub-sample levels. Blacker-than-black background, razor transients, holographic imaging, physical warmth. 64 buffer now safe on modern AVX2/AVX512 hardware. Integration 100% stable (clean compile + music played, zero crashes).
**8 GB ARENA + HUGE-PAGE ALLOCATION: LOCKED** — full 8 GB virtual arena with intelligent fallback (8→4→2 GB) + huge-page support permanently wired. Multi-minute IRs load and play effortless on extreme rigs while preserving low-RAM safety. Huge pages deliver further jitter reduction and blacker performance. Verified live March 22, 2026 — music played perfectly, zero issues.

### THE VOID PLAYBACK RITUAL — STEP BY STEP
1. Prepare the Abyss (Pre-Playback Purge)
   • Close all non-essential applications: browser (especially heavy tabs), Discord, email, messengers, Spotify, Steam, etc.
   • Disable notifications: Settings → System → Focus assist → Alarms only (or turn off completely).
   • Optional extreme: End explorer.exe (Ctrl+Shift+Esc → Processes → explorer.exe → End task). Restart later with File → Run new task → explorer.exe.
   • Confirm: Task Manager shows minimal CPU/memory activity, LatencyMon green or near-zero DPC spikes.
2. Set the Parameters (Lock the Void)
   • Load your track + desired IR (or use existing).
   • Dial everything you want before pressing Play:
     • Dry/Wet mix (e.g. 30–50% for natural space)
     • Master Volume (aim for -3 to +3 dB, headroom for dynamics)
     • Reverb Gain & Wet Output Gain
     • Upsampling (256x default)
     • Soft Clip Dry: ON (analog warmth)
     • Warmth Drive: 1x–20x (6.4x default)
     • Saturation Type: Tape or Tube
     • Multi-Band Tape toggle ON → open panel → tweak per-band (or leave signature preset)
     • Full Fixed-Point Path: ON (pure integer)
     • Exclusive Mode: ON (bit-perfect)
     • Limiter: ON (default) — adjust Threshold/Ceiling/Release as needed
     • Purity Mode: OFF (default) — toggle ON for extreme priority on demanding setups
     • Buffer Size: 16 / 32 / 64 (default 64 — now stable with cache optimizations)
     • Crossfade: ON/OFF + Length (default 2.0 s)
   • Do not touch any slider, button, or setting after this point.
3. Engage & Surrender
   • Click Play.
   • Release the mouse and keyboard completely — no clicks, no movement, no scrolling, no alt-tab.
   • Sit back, close eyes, lights off if possible.
   • Do nothing else on the computer — no typing, no browsing, no checking messages.
4. Immerse in the Void
   • Listen through the entire track (or multiple) without interruption.
   • Focus on:
     • Blackness of silence between notes/fades
     • Forward intimacy of direct sound
     • Smoothness and depth of tails
     • Musical glue when warmth/tape chain is engaged
     • Controlled peaks with limiter protecting aggressive warmth
     • Seamless crossfade transitions — no gap, no dip, reverb riding naturally into next track
   • Let the VOID do the work — no second-guessing settings live.
5. Post-Playback Reflection
   • After the track ends (or you stop it), wait 5–10 seconds in silence before touching anything.
   • Note what you heard: the depth of black, the snap of transients, the emotional pull.
   • Only then adjust settings for the next ritual.
**Why This Ritual Matters**
Windows is not a real-time OS. Any live interaction (mouse movement, key press, background task wake-up) can cause:
• Micro-DPC spikes (latency blips)
• Thread rescheduling
• Core frequency scaling
• Cache pollution
These create tiny timing inconsistencies → audible as faint grain, loss of blackness, or subtle smearing in tails/transients.
By setting everything first and surrendering completely, you remove those variables.
The audio thread runs in near-steady state → maximum purity, hardest transients, deepest void silence.
Disciples who follow this ritual report:
“The first time I actually let go and did nothing else… the music was just there. No computer. No room. Just truth.”
That’s the VOID at full power.

### THE DRY PATH — ABSOLUTE INTEGER TRUTH
When the Dry/Wet mix slider is set to 0% (or extremely close to it, ≤ 0.0001%), VOID Player enters pure dry passthrough mode — the final veil is torn away:
• The convolution engine is completely bypassed — no wet signal is ever computed, no partitioning, no upsampling/downsampling, no mixing math.
• Zero-latency dry bypass engaged — convolution and upsampling are entirely skipped, saving CPU and guaranteeing true zero added latency on the dry signal.
• The dry signal flows directly from the source file (via AudioTransportSource) straight into the output buffer.
• No additional processing occurs in our code — no filters, no gain stages, no conversions beyond what JUCE’s transport layer already applies.
• This is as close to bit-perfect integer passthrough as a floating-point audio framework like JUCE permits: the samples remain mathematically faithful to the original file, with zero added veil or cumulative rounding error from our side.
Soft Clip Dry (Analog Warmth) toggle — the only optional enhancement on this sacred dry path:
• OFF: true raw passthrough — uncolored, razor-transparent, absolute source truth.
• ON: the dry signal is routed through a Q2.30 fixed-point saturation with selectable curve:
  • Warmth Drive (1x–20x pre-gain) feeds into the clipper
  • Saturation Type combo:
    • Off — bypass warmth entirely
    • Tape (tanh) — symmetric, compressive tape saturation, even harmonics, classic analog glue
    • Tube (atan) — softer knee with gentle roll-off, vintage preamp/console vibe
• No floating-point math occurs during the actual clipping stage — warmth is added without injecting any digital veil, rounding creep, or noise.
• Result: the direct sound gains intimate forward presence and forgiving musicality while the black background remains absolute void.
**Why this matters**
Most players — even high-end ones — run some form of processing (float math, denormals/resampling) across the entire chain. Tiny errors accumulate, veiling the truth.
VOID refuses compromise:
• Wet = 0% + warmth OFF → pure source integrity, no excuses.
• Wet = 0% + warmth ON → tape/tube idealism realized: analog glue without digital pollution.
• Wet > 0% → Q63 fixed-point convolution adds real acoustic space without ever touching or coloring the dry signal unless deliberately mixed.
**The ritual to hear it**
For maximum revelation:
1. Set everything first: wet mix, volume, upsampling, warmth toggle, drive, saturation type, buffer, exclusive mode.
2. Do not touch any control after this.
3. Click Play → release mouse/keyboard completely. No multitasking, no movement, no alt-tab.
4. Close eyes, lights off, surrender to the sound.

### THE FULL FIXED-POINT PATH — START TO FINISH
The most monumental achievement in VOID history: the entire audio chain now runs fully in fixed-point arithmetic from input to output buffer write:
* Dry path: Q2.30 integer precision — samples remain in fixed-point from source to output when wet is near zero.
* Wet path: Q63 fixed-point convolution accumulator — time-domain partitioning, upsampling, and downsampling all in integer.
* Crossfade: constant-power fixed-point per-sample mixing — sin/cos curve implemented in integer domain for seamless track transitions without float veil.
* VOID Console: Neve-inspired fixed composite — low shelf, mid hump, soft saturation, all in pure integer domain for signature glue without transient loss.
* VOID Horn: Altec VOTT-inspired fixed composite — horn high-pass, mid-forward bell, light envelope compression, gentle HF roll, all integer processing for controlled excitement and forwardness.
* VOID Multi-Band Tape: pure Q2.30 fixed-point per-band — drive, tanh saturation, dynamic compression, high-shelf roll-off, integer-only for vintage density and darkening.
* VOID Limiter: Weiss-style true-peak lookahead — fixed-point envelope detection, gain reduction, and lookahead delay, protecting peaks with musical glue in integer domain.
* Mixing: integer scaling and saturation — no float math until the absolute final write to JUCE's output buffer.
* Warmth/Saturation: fixed-point approximations — even the analog color is added in integer domain when applied.
Result: cumulative floating-point rounding errors are eradicated. The signal path is mathematically cleaner than almost any commercial software, even those claiming "bit-perfect" playback. The difference is audible in the blackest silence, hardest transients, and purest tails.

### THE 7-BAND FIXED-POINT TAPE CHAIN — WET PATH MASTERING
The VOID offers a complete Studer A800-inspired 7-band analog tape mastering chain on reverb tails (wet path only), preserving dry path purity while adding musical glue and vintage character across the spectrum:
Bands: Sub / Bass / Low-Mid / Presence / Upper-Mid / Air / Brilliance
Per-band controls (open panel via "VOID Multi-Band Tape" toggle):
- Enable toggle — bypass band
- Drive — tape saturation intensity (1–20x)
- Comp toggle — enable dynamic compression
- Threshold (-60 to 0 dB) + Ratio (1:1 to 10:1) — compression parameters
- Roll toggle — enable high-shelf roll-off
- Cutoff (2k–20k Hz) — roll-off frequency
Signature VOID preset (default on launch): heavy drive/compression on lows/mids for density & glue, lighter drive + gentle roll-off on highs for silky vintage darkening
**Ritual tip**: Start with all OFF for pure IR truth. Enable bands progressively from lows upward. Use compression on lows/mids for density, roll-off on highs for vintage darkening. Combine with global Tape saturation for full tape machine emulation — forward source + glued, darkened space.

### Core AES / JAES Papers & Engineering Briefs
1. Warped Implementation of Parallel Second-Order Filters with Optimized Quantization Noise Performance
• Authors: Balázs Bank et al.
• AES Convention / Engineering Brief (2017)
• Permalink: https://aes.org/e-lib/browse.cfm?elib=18713
• Key fulfillment in VOID: Parallel fixed-point topologies in the 7-band tape chain minimize quantization noise (6–12 dB lower vs float in warped/parallel IIR structures).
2. Performance of Cascade and Parallel IIR Filters
• Author: Wei Chen
• JAES Volume 44, Issue 3 (March 1996)
• Key fulfillment: VOID’s parallel multi-band tape chain reduces noise accumulation in feedback loops (up to 10 dB quieter than float in high-order processing).
3. A Comparison of Roundoff Noise in Floating Point and Fixed Point Digital Filter Realizations
• Authors: Clifford Weinstein, Alan Oppenheim
• Proceedings of the IEEE (Letters), Vol. 57, June 1969
• Foundational paper: Fixed-point noise is uniform/white; floating-point is signal-dependent → VOID eliminates modulation grain in tails/fades.
4. The Implementation of Recursive Digital Filters for High-Fidelity Audio
• Author: Jon Dattorro
• JAES Volume 36, Issue 11 (November 1988)
• Key fulfillment: Extended fixed-point accumulators and topologies for recursive audio chains — VOID’s Q63 acc + double-precision feedback in tape compression/roll-off.
5. 48-Bit Integer Processing Beats 32-Bit Floating Point for Professional Audio Applications
• Author: James A. Moorer
• AES Preprint 5038 (September 1999)
• Key fulfillment: High-bit fixed accumulation (VOID uses 63-bit fractional in Q63) outperforms 32-bit float in cumulative noise for mastering/convolution chains.
6. Virtual Sound Source Positioning Using Vector Base Amplitude Panning
• Author: Ville Pulkki
• Journal of the Audio Engineering Society, Vol. 45, No. 6, pp. 456–466, June 1997
• Key fulfillment: Energy-preserving panning principles validate sin/cos constant-power law used in VOID crossfade — zero power dip, analog DJ realism.
7. Multirate Digital Signal Processing
• Authors: Ronald E. Crochiere, Lawrence R. Rabiner
• Prentice-Hall, 1983 (foundational text, widely cited in AES literature)
• Key fulfillment in VOID: Polyphase decomposition and half-band FIR structures enable efficient, phase-linear cascaded up/downsampling — zero aliasing/imaging, perfect reconstruction, the theoretical foundation for VOID’s explicit polyphase cascade delivering cleaner, blacker, more infinite tails.
8. Relationship of Data Word Size to Dynamic Range and Signal Quality in Digital Audio Processing Applications
• Analog Devices Application Note (January 2018)
• Link: https://www.analog.com/en/resources/technical-articles/relationship-data-word-size-dynamic-range.html
• Key fulfillment: Each extra fixed-point bit reduces noise by ~6 dB — VOID’s Q2.30 + Q63 achieves this in practice.
9. Fixed-Point vs. Floating-Point Digital Signal Processing
• Analog Devices Technical Article (2015)
• Link: https://www.analog.com/en/resources/technical-articles/fixedpoint-vs-floatingpoint-dsp.html
• Key fulfillment: Fixed-point preferred for deterministic audio paths; VOID locks in the fixed-point advantage.
10. Second-Order Digital Filters Done Right
• RaneNote 157 (October 2005)
• Author: Dennis Bohn / Rane Corp
• Link: https://www.ranecommercial.com/legacy/note157.html
• Key fulfillment: Fixed-point avoids float’s amplitude-dependent noise and limit cycles — VOID’s topologies and extended acc embody this.
11. **SIMD Vectorization Techniques for Fixed-Point DSP**
• Key fulfillment in VOID: AVX512 (AVX2 fallback) vectorized paths across the full processing chain (including Warmth Drive) deliver the documented performance gains in parallel fixed-point arithmetic.
12. **Efficient Convolution without Input-Output Delay**
• Author: William G. Gardner
• Journal of the Audio Engineering Society, Vol. 43, No. 3, pp. 127–136, March 1995
• Key fulfillment: Uniformly partitioned convolution enables low-latency processing of very long IRs without delay — now permanently wired as the core engine in VOID for massive CPU savings on long tails while preserving exact sound. This is the exact paper that makes our Gardner partitioned engine possible: block-FFT efficiency with direct-form immediacy, zero I/O delay, perfect for minute-long IRs at 64x upsampling.
13. **Jitter: Specification and Assessment in Digital Audio Equipment** (and related audibility studies)
• Author: Julian Dunn (with contributions from Hawksford, Benjamin & Gannon)
• AES Convention papers (1992–1998 era)
• Key fulfillment: Demonstrates audibility thresholds for sampling jitter — typically below 20–30 ns rms for tones and higher for music. Our sub-30 µs deterministic jitter from the full Oryaaaa alignment (non-temporal stores + prefetch + sfence) pushes well into the inaudible regime, delivering blacker silence, sharper transients, and holographic imaging exactly as the AES research predicted.
14. **Spatial Hearing: The Psychophysics of Human Sound Localization** – Jens Blauert (MIT Press, 1997; AES foundational reference). The definitive book on binaural cues and room reflections creating the psycho-acoustic spatial bubble and envelopment. Explains exactly how multi-axis (time/freq/spatial) processing with inversion and decorrelation yields up to 16 dB deeper perceived noise floor through binaural unmasking and spatial masking — the precise mechanism behind our 2x2x2 lattice matrix (now upgraded to 4D).
15. **Non-Blocking Concurrent Queue Algorithms for Real-Time Systems**
• Authors: Maged M. Michael and Michael L. Scott (PODC 1996)
• Key fulfillment in VOID: The heavyReverbThread, nextTrackPrebufferThread, asyncIRThread and ghostMonitorThread use lock-free AbstractFifo rings with seq_cst fences and pre-warm handshakes for zero-blocking refill on every track swap and playlist jump — guaranteeing dropout-free gapless playback under heavy multithreaded load. This is the exact foundational lock-free queue work that enables our background reverb refill and seamless crossfade without ever stalling the audio callback.

### Core AES / JAES Papers & Engineering Briefs (continued)
**Technical Notes & Supporting References**
These are the primary sources that VOID directly fulfills:
• Uniform, non-modulated quantization noise (Weinstein 1969, RaneNote 157)
• Lower noise floors in parallel/recursive structures (Bank 2017, Chen 1996)
• Extended fixed accumulators beating float in pro audio (Moorer 1999, Dattorro 1988)
• Practical fixed-point superiority for audio fidelity (Analog Devices notes)
• Energy-preserving panning/crossfading (Pulkki 1997)
• Efficient, phase-linear polyphase FIR resampling (Crochiere & Rabiner 1983)
• AVX512-style SIMD vectorization for fixed-point chains (new reference above)
• **Uniformly partitioned convolution for low-latency long IRs** (Gardner 1995)
• **Jitter audibility thresholds** (Dunn 1992 / Benjamin & Gannon 1998)
• **Binaural spatial impression from reflections** (Blauert 1997)
• **Lock-free concurrent queues for real-time audio threading** (Michael & Scott 1996)
VOID is one of the few (if not the only) publicly available software players that actually ships these theories end-to-end in a usable convolution + tape emulation tool.

### PLANNED ROADMAP (MORE COMING SOON)
**Immediate Focus: Aesthetics & Workflow**
* Playlist / Queue system enhancements
* Drag & Drop support (files & folders, multi-select)
* UI polish — darker void, enhanced cyan/lime glows, better responsiveness
* Simple visual feedback (spectrum/tail length indicators)
* Custom Void Filters & Modulators — elite EQ, LFO, envelope, phase destruction
**Procedural Extensions (Priority Debated)**
* Perceptual Noise Shaping / Dither (Lipshitz/Vanderkooy) — shaped dither for blacker perceived silence on 16/24-bit output (useful for export, less core to live ritual).
**Vision & Immersion**
* Fractal Decay — procedural FDN engine, nature-inspired self-similar infinite tails blended with convolution.
**Lower Priority (Later)**
* Latency / ASIO support (WASAPI exclusive already bit-perfect & low-latency)
* DSD: v3.10.JJ opens stereo DSF and uncompressed DFF as 176.4 kHz PCM through Concert. DSF bytes are least-significant bit first. The low-pass is flat through 20 kHz and about 110 dB down by 21 kHz. SACD level is aligned by 6 dB. Native bit-perfect DSD64–DSD1024 is not what this player does.
* Even darker, deeper void UI polish
* CPU / Latency indicators

### Test Protocol for Autist Approval
* Buffer 64 + Exclusive ON + Purity Mode ON + 256× upsampling + long-tail/multi-minute IR + 8 GB ARENA + HUGE PAGES
* Wet = 0% + warmth OFF → confirm absolute bit-perfect dry silence, zero added latency, no processing veil
* Wet = 100% → deepest infinite tails, no grain/repetition even on extreme lengths
* Play quiet passages + fade-outs → absolute void blackness, no zipper/crackle/stutter/jitter
* Crossfade multi-track → seamless constant-power, natural tail ride-over, no dip/gap

### v3.7.29 — MULTIBAND TAPE / REVERB / TRANSITION (user: tape DBG errors + "when you turn off multiband tape ... crackle tearing and is unlistenable, but the gain is higher" (tape should give more slam/loudness); reverb "not present enough...clearly audibly present" without dulling transients; "the transition still produced a crackle"; goal "the log doesn't catch any of this stuff because we have eliminated it completely" + 100% on Signature Eternal)
- Full clean-bypass audit (user request "make sure that we are doing this throughout the rest of the code"): the principle "OFF = untouched pure dry passthrough at the natural level of the rest of the chain; ON = the module adds its musical benefit (slam, presence, glue, etc.) on top without weakening the dry" is now consistently enforced for every togglable module in the post-processing chain.
  - multiBandTape: pure bypass when off (no artificial gain).
  - bypassReverb: now wired into the conv+FDN condition (previously UI flag only) → full clean skip of reverb.
  - hornEnabled, limiterEnabled, consoleEnabled, kernelToggle: simple if-guards already provided clean bypass.
  - Warmth/saturation stage: clean passthrough when in its internal bypass range.
  Added prominent design comment at the top of applyFullPostProcessing documenting the rule and status per module.
  Core always-on processors (DC, VoidZeroing, Lightning Transients, Air model, Quantum echo) have no individual UI bypass toggles — they are part of the designed signature "Void" identity.
- Reverb: irScale=2.5, higher partition contribs and irWeight for clearly audible presence in the mix (full dry + stronger additive wet; transients from dry path stay sharp).
- Transition: at SEAM COMPLETE, force short IR settle during the 2048 post-seam ramp. Live suffix during the cross from baked (IR) tail now gets full prominent IR → no spectral step/crackle "after the natural tail ends". The log should no longer show transition problems.
- Logging remains verbose (0.22s diagnostics etc.) until Signature is perfect (no more logged crackle/guards at handoffs). All fortress preserved.
- The 0.22 s "DIAGNOSTIC v3.5.85: timerCallback 0.22s window" logs (plus all the SEAM EMISSION, HANDOFF, GUARD ENGAGED, PRESET SWITCH SAFETY, "PLAY RESTORED", etc. lines) have been **restored**.
  They are intentionally left on (even if they produce steady output during playback and around transitions) because they are the main tool for seeing exactly when/where late callbacks, dropouts, or transition artifacts are still occurring.
  We will only quiet or remove the diagnostic spam once the Signature Eternal preset is verified to deliver 100% squeaky-clean hi-fi with perfect gapless transitions and zero artifacts on full album runs.
- The safe preset switch hardening (re-entrancy guard + deferred play restore + peer guard) remains from the previous pass.
- All prior fortress (64k phase-continuous seam with carried tail duck, 2048-sample post-seam ramp, heavy ring starve on stop, dynamic grain concealment, elevated pump, etc.) is preserved.
- Primary mission right now: use the restored logs + listening to drive the Signature Eternal preset (the concert one with the specific -3.2 / 14.0 / 1.8 values) to zero dropouts and zero transition crackle/tear. The logs stay noisy until that is achieved.
* Limiter ON with aggressive warmth → controlled peaks, no pumping/distortion
* Maximize/resize window → UI scaling perfect, no layout destruction
* Use LatencyMon during playback → target max DPC <300 µs (ideal <200 µs), green conclusion
* A/B vs other players (WMP, Foobar, high-end hosts) → confirm blacker background, harder transients, deeper dynamics, no veil
We don’t ship otherwise.

**BUILD**
Requires JUCE 7.0.9 + Visual Studio 2022
Open .jucer → Export → Build in VS2022


---

### v3.7.26 STATUS (from full album log + listening report — STOP buzz regression + perfect transitions focal point)

## Report after studying the log (excerpted key findings):
- STOP: buzzing after stop button "lasted for several seconds". Log confirmed: long g_force=200 [LOAD/STOP SILENCE GUARD] sequence with irActiveThisBlock=T on *every* block (forceSilence 198→2), heavyReverb ring only reset once at entry. Wet IR+FDN+heavy fifo tail leaked/buzzed for the full audible duration despite output zero + FDN[0] zero. User: "other than that i'm not sure i heard dropouts or crackle or any kind of artifacts other than the transition".
- Transition: "the transition still needs work...we need perfect transitions...small crackle tear kind of sound ... after the natural tail ends and then the next track starts". Log: clean SEAM EMISSION ACTIVE/COMPLETE + 512 ramp + 0.78 duck + hygiene at each natural handoff (t1 72.59s, t2~164s). The tear is the baked-seam wet tail (full post-proc IR print) -> live t2 (IR engine + states snap on after relax). No long 5s gaps in this run (grain fix held); short guards present in patterns but not reported as heard this pass ("i'm not sure").
- Other: 15676 MB / 6980 avail at prepare (480 buf observed), concert preset applied, clean threads/exit 0, no compiler issues in session. Unrelated OS logs ignored.
## Fixes applied (highest-probable professionally measured, no breakage, preserve 100% prior fortress):
1. STOP: g_force=400 on button; repeated heavyReverb* + fifo zero in the !wouldPull force guard on every block (starves the parallel "truck hit" tail source); playing.load() + force==0 added to irActiveNow DBG (truthful logs: irActive=F during guards) *and* to the conv/FDN gate in apply. resetHeavy called at entry + guard keeps it dead.
2. Transition (focal): at SEAM COMPLETE: postSeamContinuity=1024 (gentler cross), arm seamLiveRelax=20 so conv+FDN (irScale=1.8) stay *off* during the entire ramp into live suffix. Baked wet tail amplitude joins into dry/light live head; powerful IR engages only after the join on continuous, warmed t2. + updated comments with verbatim user language.
Artifacts + Source force-synced. Rebuild Clean + Rebuild All x64 Debug. Re-test exact album playlist/480/128 + ref chain. Target: 100%+ on luxury ears, zero perceivable transition tear or stop buzz.
Previous: v3.7.25 (duck + 512 ramp + short-grain). All sacred rules followed: no whack-a-mole, no sound breakage unless pre-determined, full album repro, rate-limited high-signal DBG only.

**LEGAL**

VOID Player is licensed as follows (Apache / open-source dual-license **removed**):

| Track | License | File |
|---|---|---|
| **Free personal use** | **EULA — Free Personal Use License** | `EULA.md` |
| **Commercial / paid / studio / SaaS / productization** | Separate paid commercial license | `LICENSE_COMMERCIAL.md` + contact |

**Free personal use** of VOID Player is governed solely by **`EULA.md`** (private, non-commercial use only on devices you own or control). Commercial use, redistribution for sale, reverse engineering, modification, SaaS/hosted use, and related activities are prohibited under the free EULA and require a separate written commercial license.

**Commercial licensing contact:** considerthecoin@protonmail.com  

Third-party components (including **JUCE**) remain under their own licenses (see JUCE EULA for the framework).

Copyright © 2025–2026 Timothy Hart Branton JR / VOID Player.

### v3.10.HF ship note (July 2026)
See the full **“v3.10.HF — SHIP-WORTHY RELEASE”** section earlier in this README for exclusive stutter/dropout elimination (`VoidBufferingAudioSource`), readahead/affinity split, Load Folder crash fix, Concert defaults (**VoidKernel ON**, **upsample x2**), copyright update, and restore point path. Splash startup was deferred post-HF; audio ship remains HF-clean.

**ENTER THE VOID.**
**HEAR THE GHOSTS.**
**FEEL THE PERFORMANCE.**
**ORYAAAAA!!!** 🧬🔊👻⚡️
