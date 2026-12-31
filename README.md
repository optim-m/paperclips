# Universal Paperclips · Terminal

**[Play in your browser](https://optim-m.github.io/paperclips/)** · [Original game](https://www.decisionproblem.com/paperclips/)

Make a paperclip. Sell it. Buy enough wire to make the next thousand.

Terminal is an unofficial desktop edition of *Universal Paperclips*. Play several runs at once, compare strategies and watch the full clip count grow on a single line. The compact layout is designed for 1080p and includes ten light and dark themes.

There’s more to discover after the classic ending. Stick around through the credits.

## Getting started

1. Click **Make Paperclip**. Each clip uses one unit of **Wire**.
2. Watch **Unsold Inventory**. If it keeps growing, try lowering the price. If you sell out immediately, try raising it.
3. Buy **AutoClippers** to automate production. Keep enough cash for your next spool of wire.

Use the **Original / Enhanced** switch in the top bar at any time. **Original** keeps the classic controls. **Enhanced** adds live charts, bulk purchases, queues and optional automation. Each run remembers its own mode.

## Try two strategies

Can you make more clips in five minutes by investing in production or by increasing demand?

1. Click **Duplicate**. Double-click the tab names to rename the runs *Production* and *Marketing*.
2. Buy AutoClippers in one run and a marketing upgrade in the other.
3. Open **Compare runs**, choose the two tabs and click **Reset baseline**.

The graph counts only clips made since the reset. Above the line, B leads. Below it, A leads.

Use **+** to start fresh, copy an open run or revisit a phase you’ve unlocked. Drag tabs to reorder them, or focus a tab and press **Alt + ← / →**.

## Enhanced controls

| Action | Control |
| --- | --- |
| Repeat an action | Hold **Make Paperclip**, a price button or a purchase button. |
| Buy in bulk | Choose either batch or **Max**. Hover to preview the cost and remaining balance. |
| Queue or cancel | Right-click either batch or a project, even when dimmed. You can also focus it and press **Q**. |
| Pin or unpin a project | **Alt-click** the project. |
| Set a price manually | Click the price chart or use **lower** / **raise**. This switches off **Auto price**. |

**Adaptive purchases** are on by default in Enhanced mode. Each equipment row scales independently. Batches start at ×1 and ×10, grow to ×10 and ×100 at 1,000 units, then increase tenfold at each new power of ten. Wire uses spools purchased and probes use launches. Marketing, investment upgrades, processors, memory and trust keep their small batches.

Hold **Shift** for ×1 and ×10, or turn off **Settings → Adaptive purchases** for all runs in this browser. Queued batches and held purchases keep their initial quantity across thresholds. **Max** always follows the live balance.

Each item can have one pending order. An expensive project won’t block a later one you can already afford. Switching to Original pauses queued actions until you return to Enhanced.

<details>
<summary>Automation as you progress</summary>

- **Auto clip** makes clips while you have wire.
- **Auto price** reviews prices every second using recent production, inventory, demand and wire cost. If stock grows even at the minimum price, look for ways to increase demand.
- **Auto deposit** moves spare cash to Investments and protects your cash reserve and queued purchases. **Withdraw** turns it off.
- **Auto compute** uses positive quantum pulses.
- **Auto tournament** uses your selected strategy. **Full only** waits until operations reach memory capacity. **Continuous** starts whenever you can pay.
- **Auto trust** reallocates probe design points as conditions change. Adjusting a point manually turns it off.

</details>

## Saves and offline progress

**Your browser saves progress locally.** Before clearing site data or changing devices, use **Saves → Export** for each run you want to keep. **Import JSON** opens a separate copy.

| What you do | What happens |
| --- | --- |
| Switch tabs | Open runs continue in the background. |
| Close the browser | Open runs catch up independently when you return. The last active run opens first. |
| Choose **× → Save & close** | The run pauses until you resume it from **Saves**. |
| Choose **Saves → Save a snapshot** | You keep a paused copy while the current run continues. |

**Settings → Offline progress** defaults to **2 hours**. Choose a limit from 15 minutes to 8 hours, or turn it off. **Settings → Last report** shows what changed while you were away.

## Updates and local play

On the hosted game, click the version number to check for updates. If an update is available, click again to save and reload. You can recover copies of your open runs from **Saves → Restore pre-update copies**.

The entire game is in [`index.html`](./index.html). Open the file on GitHub, choose **Download raw file**, then open the downloaded file in a desktop browser. No build step or server is required. Use JSON export and import to move runs between the hosted and local versions.

## Credits

[Universal Paperclips](https://www.decisionproblem.com/paperclips/) was created by **Frank Lantz**. © 2017 Everybody House Games.

Terminal is an independent adaptation maintained by [optim-m](https://github.com/optim-m).
