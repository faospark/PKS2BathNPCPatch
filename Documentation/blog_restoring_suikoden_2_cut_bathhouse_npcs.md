# Soaking With the 108 Stars: Reverse-Engineering Suikoden II’s Cut Bathhouse NPCs

*How a 28-year-old PlayStation mystery hiding inside `hp_furo` turned into a forensic dive through `GameAssembly.dll`, null-pointer traps, gender bitmasks, and a secret 8-bather engine.*

---

If you have ever played *Suikoden II*, you probably remember recruiting **Tetsu** and unlocking the Dunan Castle Bathhouse. It is one of the series' most charming downtime spots: you remodel the tub from plain wood to marble, rock, or cypress, display antiques that spawn floating wooden ducks or dragon steam plumes, and watch your active combat party soak behind a wooden partition separating the men's and women's sides.

In vanilla *Suikoden II*, however, the bathhouse has a strict bouncer: **only your active combat party (up to 6 characters) is allowed in.** Your strategists, shopkeepers, vault keepers, and story companions—Shu, Apple, Leona, Barbara, Jeane, Richmond, Dr. Huan, Teresa, Pilika—never set foot inside.

Or so it seemed.

When you unpack the game's bathhouse sprite atlases (`hp_furo_00_atlas` through `hp_furo_37_atlas`), you find something remarkable sitting right there in both the 1998 PlayStation original and the 2025 *Suikoden I & II HD Remaster*: **Konami's artists drew full bathhouse soaking sprites for dozens of non-combatant castle residents.**

Even weirder: for decades, whenever players tried to force those NPCs into the bath using save editors or cheat codes, the game immediately froze or crashed.

While building **[PKS2BathNPCPatch](../README.md)** for Project Kyaro, we decided to open up `GameAssembly.dll`, trace the bathhouse engine line by line, and find out *why* Konami's cut feature broke—and what it would take to bring it back properly.

---

## 1. The Crash That Never Needed to Happen

The first mystery was why non-combatant NPCs instantly crashed the game on bath entry.

Disassembling `EventOverlayClass.f_main$$CreateFuroChara` (`0x182015de0`) gave us the answer in about ten instructions:

```x86asm
; Loop iterating through party members (ebp = 0..party_count-1)
0x18201604e: movzx   esi, byte ptr [rax + rcx + 0x20] ; esi = chara_id
0x182016053: mov     ecx, ebp                         ; ecx = party slot index
0x182016059: call    0x181a2f1f0                      ; G2_SYS$$G2_gra_dat (returns P_GRAPH_DATA)
0x18201605e: test    rax, rax
0x182016061: je      0x182016725                      ; Crash if P_GRAPH_DATA is null
0x182016067: cmp     qword ptr [rax + 0x28], 0        ; P_GRAPH_DATA.field_data
0x18201606c: je      0x182016725                      ; CRASH: NullReferenceException!
0x182016072: cmp     qword ptr [rax + 0x20], 0        ; P_GRAPH_DATA.battle_data
0x182016077: je      0x182016725                      ; CRASH: NullReferenceException!
```

Combat characters (`ID 0..82`) have valid `field_data` and `battle_data` structs inside `P_GRAPH_DATA`. Non-combatant castle NPCs (`ID >= 83`) don't fight or walk around in battle formations, so those pointers are `null`. The moment `CreateFuroChara` checks them, the game throws an access violation (`c0000005`).

**Here is the punchline:** the bathhouse **never actually uses `field_data` or `battle_data`**.

Immediately after those checks, `CreateFuroChara` computes the character's sheet and slot straight from their ID:

- `atlas_group = (chara_id - 1) / 5`
- `slot_index  = (chara_id - 1) % 5`

...and hands it off to `CreateFuroAnime` (`0x181ff6590`) to render directly from `hp_furo_XX_atlas`. The crash was purely an unnecessary precondition check. Returning a harmless dummy `P_GRAPH_DATA` object from a Harmony hook on `G2_SYS.G2_gra_dat` neutralizes it on the spot.

---

## 2. The 83-Element Array Cliff

Fixing the graphics crash got NPCs past `CreateFuroChara`—only to hit a second wall milliseconds later in `CreateFuroEquipAnime` (`0x182016750`).

When bathers enter the tub, the engine checks whether anyone has bath accessories equipped (towels, soaps, etc.) by calling `f_main.CheckfuroItemEquip`, which queries `G2_SYS.G2_varia_dat(chano)`.

In *Suikoden II*, the variable character stat table `c_varia_dat` is a fixed-length array of **83 elements (`0..82`)**. Pass in Apple (`85`) or Shu (`89`), and `G2_varia_dat` bounds-checks against `83` and throws an immediate `IndexOutOfRangeException`. The same goes for `G2_hoka`.

Since non-combatant NPCs don't have equipment inventories anyway, prefixing `G2_varia_dat`, `CheckfuroItemEquip`, and `G2_hoka` to safely short-circuit for `ID >= 83` clears the second hurdle cleanly.

---

## 3. How Suikoden II Decides Who Goes in Which Tub

Once castle NPCs were actually rendering inside the bathhouse, we ran into a hilarious problem: **every single female castle NPC was sitting in the men's tub.**

To understand why, we had to look at how *Suikoden II* stores gender. Unlike *Suikoden I*—which had a clean `public byte sex` field directly on `PLAYER_DATA`—*Suikoden II* has no standalone gender property. Instead, `EventOverlayClass.f_main$$GetSeibetu` (`0x18201ab90`) resolves gender using a mix of hardcoded ID checks and equipment-permission bitmasks from `ckd_info`:

```x86asm
0x18201ac54: call      List<List<byte>>$$get_Item ; rax = ckd_info[chara_id]
0x18201ac6d: call      List<byte>$$get_Item       ; rax = ckd_info[chara_id][1]
0x18201ac72: and       eax, 0xf                   ; return (ckd_info[chara_id][1] & 0xf)
0x18201ac7a: ret
```

From there, `f_main.GetFuroPos` (`0x18201a7d0`) routes each character into one of **12 physical tub coordinates**:

- **Positions `0..5`** — Men's Tub (right side, where Riou bathes)
- **Positions `6..11`** — Women's Tub (left side, behind the wooden partition)

Digging through `GetSeibetu` and `GetFuroPos` turned up both delightful Konami craftsmanship and two classic 1998 data bugs:

- **The Unisex Branch (Case 2 — Simone & Vincent):** `GetFuroPos` checks `female_count` before placing Simone or Vincent. If no women are currently in the bath, the engine routes them to the Women's Tub (`6..11`) so they can soak by themselves. The moment a female bather is present, they move back to the Men's Tub (`0..5`).
- **Hardcoded Quirks:** **Gadget (`26`)** is explicitly hardcoded as Male (`cmp ebx, 0x1a -> 0`) and sits upright inside his own personal wooden wash bucket in the men's tub. **Shiro (`48`)** is hardcoded as Male and sits peacefully on the dry wooden deck above the water. Among the giant monsters, **Rulodia (`75`)** is routed to the Women's Tub while **Abizboah (`74`)**, **Chuchara (`76`)**, **Feather (`77`)**, and **Siegfried (`78`)** soak on the Men's side.
- **Bug #1 — Zeroed NPC Armor Masks:** Because non-combatant NPCs cannot equip armor, their `ckd_info` equipment byte is `0`. So `ckd_info[id][1] & 0xf` evaluated to `0` (Male) for **every female castle resident**—dumping Apple, Leona, Barbara, Jeane, Teresa, and Pilika straight into Riou's tub.
- **Bug #2 — Misflagged Vanilla Males:** Conversely, vanilla Konami data had male characters like **General Kiba** and **Alex** carrying a `0x21` byte (`& 0xf == 1`) in `ckd_info`, flagging them as female!

Enforcing canonical gender tables in `GetSeibetu` (while keeping Simone and Vincent's Case 2 unisex behavior intact) put everyone back on the right side of the partition.

---

## 4. The Hidden 8-Bather Engine

While inspecting `FURO_WORK` (`furo_h.cs`), something unexpected jumped out at us.

In vanilla gameplay, you can only ever see **6** characters in the bathhouse. Yet every single actor array inside `FURO_WORK`—`furo_pos_data`, `furo_chara_id`, `furo_chara_info`, `furo_chara_palette`, `chara_status`—is allocated with a length of **8**. And the initialization loop in `FuroInit` (`0x182019956`) is built to handle 8 actors across 12 tub spots.

Why 8? Because `PARTY_DATA.party_cha_no` has **8 slots**: `0..5` for your battle party, and `6..7` for your **convoy**!

The *only* reason vanilla caps the bathhouse at 6 characters is that `CreateFuroChara` and `GetFuroPos` call `G2_SYS.G2_pamem_num(0)`, which only counts combat slots `0..5` and ignores slots `6..7`.

By intercepting `G2_pamem_num` while inside the bathhouse (`IsInsideBath == true`), we unlocked the engine's native **8-bather capacity** without modifying a single array layout:

- Bring a full 6-person combat party? **2 recruited castle companions** still drop in to soak with you.
- Enter solo or with a small party? Empty slots up to 8 are filled automatically, alternating between male and female castle residents so both tubs feel lively.
- On `f_main.FuroEnd`, all 8 slots of `party_cha_no` are restored byte-for-byte to your exact prior party. Zero save-data footprint.

---

## 5. Sprite Forensics: Where Konami Stopped Drawing

Not every non-combatant sprite in `hp_furo` was finished before *Suikoden II* shipped. Auditing texture atlases `hp_furo_16` through `hp_furo_24` gave us a fascinating freeze-frame of late-1998 development:

### 31 Finished & Verified Castle Visitors
- **Women's Tub (12):** Apple, Leona, Hilda, Emilia, Barbara, Teresa, Yuzu, Taki, Raura, Annallee, Jeane, and **Pilika** *(static bather—her idle head is finished, but her lower eye-blink frames were left incomplete, so the patch disables blinking for her)*.
- **Men's Tub (19):** Templeton, Kiba, Fitcher, Shu, Tetsu, Dr. Huan, Jess, Alex, Tenkou, Richmond, Adlai, Gordon, Connell, Lebrante, Tessai, Pico, Alberto, Ridley, and Klaus.

### 9 Characters Left on the Cutting Room Floor
- **Marlowe (`120`), Gilbert (`121`), and Boris (`122`):** Unpainted violet and red silhouette blocks in Sheet 24—no faces, eyes, or hair.
- **Gremio (`125`):** Never drawn; Sheet 24 just holds a pasted town-NPC head fragment (`person_vi10_00_74_00`) with pink scribbles over it.
- **Tony (`104`):** Missing his own head sprite; his slot erroneously points to / duplicates Taki (`103`).
- **Yam Koo (`100`), Hans (`107`), Jude (`115`), and Maximillian (`119`):** Missing idle head frames (`v=0..24` is blank or cut off).

Seeing those unfinished silhouettes on Sheet 24 pretty much tells the whole story: Konami built the 8-actor bath engine, drew sprites for over thirty non-combatants, hit their shipping deadline with the final sheet still half-colored, and quietly restricted the bathhouse to combat party members.

We also added one narrative safeguard for **Pilika (`123`)**: in the story, Pilika leaves Dunan Castle during the Muse Peace Conference and remains in Highland for the rest of the war. Checking Story Flag 14 (`event_flag[14]`) and later war progression flags ensures she only visits the bathhouse while she is actually living at headquarters.

---

## 6. The Sneaky Trap: Protecting Vanilla Bath Vignettes

There was one last gotcha waiting for us—and it is a great reminder of why reverse-engineering the *exit* path matters just as much as the entry path.

In *Suikoden II*, special bathhouse cutscenes (`CheckCharaEvent00` through `04`)—like **Flik & Viktor** bickering in the Marble or Cypress Bath, **Nina** trying to peek over the Rock Bath partition at Flik, or **L.C. Chan, Bolgan, and Gantetsu** boiling Riou alive in the Wood Bath—do **not** trigger when you enter the tub.

They trigger only when you select **`Leave Bath`** (`FuroPhaseExitFuro00` → `FuroPhaseCheckCharaEvent`), intercepting the fade-out to play the cutscene.

When we disassembled those checks, we saw why naive NPC injection breaks them:

```x86asm
; CheckCharaEvent00 / 04 (Riou + Flik + Viktor):
call    G2_SYS$$G2_pamem_num    ; returns eax = party size
cmp     eax, 3                  ; must equal EXACTLY 3!
jne     EventFailed

; CheckCharaEvent01 / 03 (Nina/Flik/Viktor or the Muscle Men):
call    G2_SYS$$G2_pamem_num    ; returns eax = party size
cmp     eax, 4                  ; must equal EXACTLY 4!
jne     EventFailed
```

If our mod injected castle visitors into the empty slots, `G2_pamem_num(0)` would return `6` or `8`, `cmp eax, 3` would fail, and the vanilla cutscenes would silently never trigger.

The fix was clean: before injecting any visitors, `IsSpecialBathEventParty` inspects the incoming combat party. If you walked in with one of the exact vignette groups, the patch steps aside for that session, leaves `G2_pamem_num` untouched, and lets the vanilla cutscene play out with 100% fidelity.

---

## Wrapping Up

What started as a simple question—*"Can we let Shu and Apple take a bath?"*—ended up uncovering a surprisingly complete snapshot of Konami's original 1998 design: an 8-slot bathhouse engine, 31 finished non-combatant sprite sets, a handful of half-drawn silhouettes on the final texture sheet, and a couple of one-line array/null checks standing in the way.

All of these fixes live in **[PKS2BathNPCPatch](../README.md)** (part of the [Project Kyaro](https://www.nexusmods.com/suikoden1and2hdremaster/mods/6) modding suite). If you want the full Harmony hook breakdown, memory addresses, and character ID tables, check out [TECHNICAL.md](../TECHNICAL.md) and [suikoden_2_bathhouse_events_and_vignettes.md](suikoden_2_bathhouse_events_and_vignettes.md).

Now, if you'll excuse me, Riou has a marble bath to share with Shu, Jeane, and a robot sitting in a wash bucket.
