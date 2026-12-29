**This plan has been replaced.** The current graphics steps are in Castaway: main page (a private doc), To do tab. Kept here for its history.

# Ocean game graphics: scheduled work blueprint

Dec 24, 2026

Start with one hour a night at 2:00 AM Detroit time, five nights a week, on your PC. Opus creates each new look, Sonnet makes more of it, and Fable is saved for rare hard jobs. This is a guide only: nothing is scheduled.

## Which model does what

At list price, Opus costs twice as much as Sonnet, and Fable costs four times as much. Claude doesn’t publish how each model counts against a plan, so treat these as a guide until the trial runs.

| Model | List price per million tokens (in / out) | Use it for | How often |
| --- | --- | --- | --- |
| Sonnet 5.6 | $2 / $10 | More rocks, ore, coral and props from an approved example; colors and materials; placing objects; icons; screenshots; cleanup | Most nights once a look is approved |
| Opus 5.6 | $4 / $20 | Ocean waves, moonlight, underwater light and fog, the submarine, drilling effects, slow-scene fixes, weekly review | Every first version of a look |
| Fable 5.2 | $8 / $40 | Setting the overall look once, and problems Opus has failed twice | At most one run every two weeks, started by hand |


### A normal week

| Stage | Sonnet nights | Opus nights | Nights off |
| --- | --- | --- | --- |
| Creating the look (stages 1 to 3 below) | 2 | 3 | 2 |
| Filling the world (stages 4 and 5) | 4 | 1 | 2 |

If every run did the same amount of work, a filling week would cost 40% less than using Opus all five nights.

## Order of the graphics work

The goal is the moonlit mood of the mock pictures, with original art, no star dust whale, and everything at a believable size. Each stage ends with screenshots, and the next one waits for your OK.

| Stage | What you’ll see in Unity | Lead model |
| --- | --- | --- |
| 1. Look rules | A color set, a style note, a size chart in real meters (person, boats, submarine, wrecks, rocks) and one small test scene that every later run copies | Opus, or one Fable run |
| 2. Moonlit surface | Waves, moon, stars, the rowboat with its lantern and rower | Opus |
| 3. First dive | Light rays, drifting specks, the submarine, rock formations with ore, drilling effects | Opus first, then Sonnet for more rocks and ore |
| 4. First islands | The home atoll, Guam, the speed boat, the map screen | Sonnet, with Opus for the boat |
| 5. Deeper water | A different look for each depth: wrecks, hot vents, deep plains | Sonnet, with Opus for each new depth |
| 6. Challenger Deep | The trench floor and the walk-out suit | Opus, or one Fable run |
| 7. Smooth running | Steady speed on your PC, matching colors, final fixes | Opus |

Stages 1 to 4 cover the first playable version in the [design doc](design.md).

## How each run works

These should be local tasks in the Claude desktop app, because cloud tasks can’t reach the Unity project on your PC. Local tasks [run only while the app is open and the PC is awake](https://code.claude.com/docs/en/desktop-scheduled-tasks). The app has a “Keep computer awake” setting for this.

1. **Check the time.** If the PC slept through 2:00 AM, the app starts a catch-up run when it wakes. A run that starts outside 2:00 to 4:00 AM stops at once, so it can’t use up your daytime limit.
2. **Read two short files:** the look rules and the job list. This keeps each run small.
3. **Take one job** marked for that model. Skip it if you have unsaved work open in Unity.
4. **Save a restore point** on your PC before changing anything.
5. **Build it**, then check that Unity shows no errors.
6. **Take up to three screenshots** and compare them with the look rules and the size chart. Images use up the limit too.
7. **Finish:** save, update the job list and leave a two-line note with the pictures.

### Rules for every run

- Never buy anything or sign up for anything. Use art made in Unity, or free art whose license allows use in a game.
- Stay inside the “Motherload ocean” folder, and don’t upload to GitHub, because that repository is public.
- After two failed tries, stop and mark the job “needs Opus” or “needs Fable”.
- After two failed nights in a row, pause the task and tell you.

## Before anything is scheduled

- [ ] **Camera:** the suggestion is the view in the mock pictures, behind the boat on the surface and side-on underwater. The camera decides how much detail everything needs.
- [ ] **Mock pictures:** the owner likes the overall look. The person, submarine and drill are being redrawn, and stage 1 waits for his OK on those.

## Sources

Checked December 24, 2026. The list prices come from Anthropic’s model reference dated December 10, 2026.

- [Scheduled tasks on your PC](https://code.claude.com/docs/en/desktop-scheduled-tasks)
- [Cloud scheduled tasks](https://code.claude.com/docs/en/routines)
- [Choosing a model](https://code.claude.com/docs/en/model-config)
