[DMA Queue ASM68K download link](https://web.archive.org/web/20251110184813/https://drive.google.com/file/d/1z9nt6JY5lp1QLbVE7LjZvyb0c523bIWX/view?usp=drivesdk)

Certainly! Here's a well-formatted and organized version of your instructions, including the code snippets with proper indentation and comments for clarity:

### Integrating `DMA Queue.asm` into `sonic.asm`

1. **Save the File**

Save your `DMA Queue.asm` in the `_inc` folder (or your preferred include directory).

2. **Include the File in `sonic.asm`**

Open `sonic.asm` and add the following lines:

```assembly
; Buffer local label symbol configuration for ASM68K
    pusho            ; Buffer local label symbol config
    opt l+,ws+      ; Change local label symbol to '.'

    include "_inc\DMA Queue.asm"

    popo             ; Revert local label symbol config
```

*Note:* Place these lines **above** the line that includes `Nemesis Decompression.asm`, e.g.:

```assembly
    include "_inc\DMA Queue.asm"
    include "_inc\Nemesis Decompression.asm"
```

---

### Handling Flamewing's DMA Queue in ASM68K

Because Flamewing's DMA queue is only recognized by AS assemblers, we need to make some adjustments:

- **Insert these lines above your include:**

```assembly
    pusho            ; Buffer local label symbol config
    opt ws+          ; Use '.' for local labels
```

- **And these lines below:**

```assembly
    popo             ; Revert local label symbol config
```

*Your final snippet should look like:*

```assembly
    pusho            ; Buffer local label symbol config
    opt ws+          ; Change local label symbol to '.'
        include "_inc\DMA Queue.asm"
    popo             ; Buffer local label symbol config
```

---

### Define VDP Command Buffer Variables

In `Variables.asm`, add the following definitions to ensure `VDP_Command_Buffer` and `VDP_Command_Buffer_Slot` are recognized:

```assembly
VDP_Command_Buffer:       equ    $FFFFC800
VDP_Command_Buffer_Slot:  equ    VDP_Command_Buffer + 7 * $12 * 2
```

---

### Initialize DMA Queue at Game Startup

Locate the `GameInit` section and **above** the existing code, insert:

```assembly
        bsr.w    InitDMAQueue
```

This initializes the DMA queue when the game starts.

---

### Replace VBlank Code with DMA Processing

Find these lines (at `VBla_08`, `VBla_0A`, `VBla_0C`, `VBla_16`):

```assembly
        tst.b    (f_sonframechg).w ; has Sonic's sprite changed?
        beq.s    @nochg        ; if not, branch
        writeVRAM    v_sgfx_buffer, $2E0, vram_sonic ; load new Sonic gfx
        move.b    #0, (f_sonframechg).w
```

Replace **all four instances** with:

```assembly
        jsr     ProcessDMAQueue(pc)
```

This change ensures the DMA queue is processed during VBlank instead of loading sprites via RAM.

---

### Load Sonic Graphics via DMA on Game Mode Load

Identify the following points in your code:

- `GM_Sega`
- `GM_Title`
- `GM_Continue`
- `GM_Credits`
- `TryAgainEnd`
- `Level_ClrVars3`
- `End_ClrRam3`
- `loc_47D4`

At each, **insert after** the indicated lines:

```assembly
        bsr.w    ClearScreen
```

Add:

```assembly
        bsr.w    ResetDMAQueue
```

Similarly, at `Level_ClrVars3` and `End_ClrRam3`, after:

```assembly
        move.w    (v_hbla_hreg).w, (a6)
```

and at `loc_47D4` under `Hud_Base`, replace any `clr.w ($FFFFC800).w` and `move.l #$FFFFC800, ($FFFFC8FC).w` with:

```assembly
        jsr    ResetDMAQueue
```

---

### Replace Sonic's Art Loading Routine

Navigate to `"_incObj/Sonic LoadGfx.asm"` and replace its entire content with the following code:

```assembly
; ---------------------------------------------------------------------------
; Sonic Graphics Loading Subroutine
; ---------------------------------------------------------------------------
; This routine loads Sonic's graphics via DMA based on the current frame

Sonic_LoadGfx:
        moveq    #0, d0
        move.b   obFrame(a0), d0            ; Load current frame number
        cmp.b    (v_sonframenum).w, d0
        beq.s    @nochange                  ; If frame hasn't changed, skip
        move.b   d0, (v_sonframenum).w      ; Update stored frame number

        lea      (SonicDynPLC).l, a2       ; Load PLC script address
        add.w    d0, d0                     ; Double frame index
        adda.w   (a2, d0.w), a2            ; Get address of frame data

        moveq    #0, d5
        move.b   (a2)+, d5                 ; Read "number of entries"
        subq.w   #1, d5
        bmi.s    @nochange                  ; If no entries, skip

        move.w   #$F000, d4
        move.l   #Art_Sonic, d6             ; Base address of art data

@readentry:
        moveq    #0, d1
        move.b   (a2)+, d1                 ; Read entry byte
        lsl.w    #8, d1
        move.b   (a2)+, d1                 ; Second byte
        move.w   d1, d3
        lsr.w    #8, d3
        andi.w   #$F0, d3
        addi.w   #$10, d3
        andi.w   #$FFF, d1
        lsl.l    #5, d1
        add.l    d6, d1                    ; Calculate transfer address
        move.w   d4, d2
        add.w    d3, d4
        add.w    d3, d4
        jsr      (QueueDMATransfer).l     ; Queue DMA transfer

        dbf      d5, @readentry           ; Loop for all entries

@nochange:
        rts
```

---

### Final Steps

- Save all changes.
- Build your ROM.
- Test to ensure Sonic's graphics load correctly via DMA, and that the game runs as expected.

---

### Notes and Cautions

- Remember to replace the `ResetDMAQueue` calls if porting from Sonic 2's DMA code.
- Make sure your `DMA Queue.asm` is correctly formatted and located in the `_inc` folder.
- If you encounter issues, verify all address calculations and ensure the variables are correctly defined.

---

If you need further assistance or clarification on any step, feel free to ask!