# 3D crosshair RP
Adds a 3D crosshair to *Minecraft: Bedrock Edition*. The crosshair displays the directions of the positive X, Y and Z axes.

<img width="201" height="159" alt="image" src="https://github.com/user-attachments/assets/cc5f091e-0b69-40ea-a079-b5ad030e9fbe" />

## Current limitations
Due to [MCPE-219473](https://report.bugs.mojang.com/servicedesk/customer/portal/6/MCPE-219473), I have been forced to use a workaround involving the paper doll (live player renderer) to get the pack to work in first person. This comes with a few undesirable effects:
- The crosshair only renders when the paper doll is active. This means that the player must be flying in creative mode, sprinting, crouching, crawling or swimming. Note that the "hide paper doll" setting does not need to be disabled; the pack automatically creates an invisible paper doll renderer off-screen.
- The pack renders a fallback static crosshair if the paper doll is inactive. This crosshair is currently not a HUD element, and cannot be changed by other packs easily.
