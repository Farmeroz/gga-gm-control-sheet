# GGA GM Control Sheet

## 0.5.2 - Optional Wallet Assistant integration

When Wallet Assistant 0.1.1 or later is active, open Configure to select Available, Holdings, Coin weight and Pending. Click a financial value to open that character's wallet. The party totals follow Wallet membership even if you filter the roster. Wallet Assistant is optional.

## 0.5.1 – GGA 0.18.28 compatibility

Fright Checks enforce the Rule of 14 (GURPS 4e, p. B360) through the modifier handler used by your GGA version. Earlier 0.18.x releases retain the original handler.

Version 0.5.1 · For Foundry VTT 14 and GURPS 4e Game Aid 0.18.x. Requires libWrapper.

View PCs and NPCs, make private GM checks, request player rolls, and apply group modifiers.

## Install or update

1. From Foundry's **Setup** screen, open **Add-on Modules**.
2. Paste `https://github.com/Farmeroz/gga-gm-control-sheet/releases/latest/download/module.json` into **Manifest URL** and select **Install**.
3. Install **libWrapper** through Foundry’s module browser if it is not already installed.
4. Open your GGA world and enable **libWrapper** and **GGA GM Control Sheet** under **Manage Modules**.

For a manual installation, download the versioned ZIP from [GitHub Releases](https://github.com/Farmeroz/gga-gm-control-sheet/releases) and extract its `gga-gm-control-sheet` folder into `Data/modules/`.

## Open and use

As GM, press **Alt+G**, click the clipboard button in the token controls, or use **Configure Settings → Module Settings → GM Control Sheet → Open control sheet**.

Drag the horizontal dividers below the character list and Group actions to resize the sections. Each section scrolls independently, and your arrangement is saved. To restore the default layout, open **Configure**, tick **Reset section sizes**, and click **Save**.

The roster follows each character’s token or tokens on the current scene and falls back to its actor when no tokens are present. Adding from Actor or Token does not create duplicate visible rows. Multiple unlinked copies retain their own HP, FP, effects, and roll targets. Rows identify their source; actions use that source. Linked tokens share actor state and group actions process that actor once. A scene change refreshes the roster and clears selections that no longer exist. Requests already issued remain bound to their original targets.

See the [GGA GM Control Sheet User Guide](GGA-GM-Control-Sheet-User-Guide.pdf) for roster setup, private checks, player requests, modifiers, presets, and configuration.

## Active effects and requested roll results

With **Casting Assistant 0.6.0 or later** enabled, badges beside each character show spells they cast and pending or confirmed effects on them, with remaining time or due maintenance. Click a badge to open the original caster's Active effects window. Self-cast effects appear once. The source records remain in Casting Assistant; the GM sheet does not duplicate timers or apply bonuses. Turn badges off under **Configure → Show Casting Assistant effects beside characters**. The module continues to work without Casting Assistant.

Choose **Requested roll results** in Rolls and messages to collect each request's effective targets, dice totals, outcomes, and margins alongside outstanding respondents. The panel reads the original roll messages and is available only to GMs. Blind outcomes are never copied to the shared request card. Keep both the original request and its roll messages in chat; older rolls without summary metadata are labelled accordingly. Reminders retain the original request and do not create another result.

## Rolls and messages

The bottom section collects private and blind rolls and whispers addressed to you, including rolls made outside this sheet. It also collects public responses made through its request buttons. Roll Clarity is optional.

Use **All**, **GM rolled**, **GM requested**, or **Player initiated** to filter by source. Your selection is saved per GM. GM messages are included under GM rolled and labelled **GM message**. A roll made from a sheet following a verbal request is Player initiated; only a recorded request response is GM requested.

Each entry shows the sender, character where available, visibility, and exact local date and time. Supported control-sheet checks include targets, totals, outcomes, and margins. Other rolls show their available total and a plain preview; use **Open original** to view the original chat card. No second chat message is posted. Blind labels keep **Player cannot see result** visible.

Your latest GM batch stays together above incoming entries. Other batches and requested responses remain grouped. Confirmation receipts and GM chat summaries are excluded to avoid duplicate entries. **Unread** is personal: opening an entry marks it read, or choose **Mark shown read**. **Show more** reveals older groups.

Collection is enabled by default. Turn off **Configure → Collect incoming GM rolls and messages** to keep only your own control-sheet rolls. Entries follow the original message recipients; a whisper to another GM is excluded. Keep original messages in chat to retain collected entries. Changing or deleting an original updates the collected view. The collection does not add actors to your roster or copy results to shared requests.

## Help

Report problems through [GitHub Issues](https://github.com/Farmeroz/gga-gm-control-sheet/issues). Include your Foundry, GGA, and module versions, the action that failed, and any error message or screenshot.

## Licence

Released under the MIT licence; see `LICENSE.txt`.

An unofficial aid for GURPS Fourth Edition. GURPS is a trademark of Steve Jackson Games. This module is not affiliated with or endorsed by Steve Jackson Games, Foundry Gaming LLC, or the GURPS Game Aid maintainers.

## Help tooltips

Hover over a control or focus it with the keyboard for a short explanation. Press Escape to dismiss the help. Under **Configure Settings → Module Settings → GGA GM Control Sheet**, turn off **Show help tooltips** to hide optional help on your client. Labels, settings descriptions, and important notices remain visible. Other users keep their own preference.

With Casting Assistant 0.6.0, target badges distinguish pending resistance from confirmed received effects and show the caster. Click one to resolve or end that target in the casting window.
