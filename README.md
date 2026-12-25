# Gym Tracker

A phone-first workout page for ticking off sets, logging weights and running rest timers.

- Five machine-based days built around chest and abs, with back, shoulders, arms and legs covered, plus an optional Saturday catch-up
- A moving drawing of every machine, with how to spot it and how to use it
- Works out your next weight: up when every set hits the top of the rep range, down after two sessions under it, lighter after three weeks off
- Weekly review of sets per muscle, changes since last time and what to raise
- Swap any machine that's taken or missing

## Where logs are saved

The same `index.html` runs in two places:

- **As a page in Claude:** logs are saved to the owner's Claude account, with a copy on the phone for bad signal. Clearing the browser doesn't lose them.
- **On GitHub Pages or opened as a file:** logs are saved only in that browser. Use **Progress > Copy backup**.

A backup copied from one can be pasted into the other under **Progress**.
