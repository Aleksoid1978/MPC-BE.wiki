1. MPC Audio Renderer may not work correctly with "Dual output".

2. To see Closed Captioning on DVD-Video you need to enable the filter "Line 21 Decoder 2". But it will work only with "Enhanced Video Renderer" (custom presenter or normal). It does not work with other video renderers.

3. LAV Video Decoder cannot output DVD-Video subtitles if you use MPC Video Renderer.

4. The menu on some DVD-Video discs displays incorrectly.
Solution: Install LAV Filters on your system. Disable the built-in DVD video decoder (View > Options > Internal Filters > Video Decoders > DVD-Video = off.

5. The 32-bit version of MPC-BE may have problems with 8K video.