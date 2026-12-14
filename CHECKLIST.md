# Checklist: fs-module-rest

Idea: the rest module = a service (kind of the shared module standard) that decides when a break is due and delivers the forms for it; it is part of Scaffold out of the box and can be switched off.

These are the open items for this repo.

- [ ] RB-0 retry (not closed): law texts verified only for Germany (ArbZG sections 4 and 5, ArbStaettV annex 6.1 has no minute numbers); still to find with the official source: EU directive 2003/88/EC articles 3 and 4 (text could not be fetched), Austria AZG (section 11 seen only in a summary), Switzerland (the official PDF names ArGV 2 article 18, not ArGV 1: check which ordinance carries the break rule). The 20-20-20 eye rule has no official source found; the DGUV guideline licence is unverified; reuse licences of all texts are still to be confirmed before they ship as data.
- [ ] RB-3: module core: break states, active-time counters on the device, break profiles read from the profile store (modes are profiles, no mode enum), commands `rest.status`, `rest.now`, `rest.postpone`, `rest.skip` (only if the profile allows; the module itself refuses otherwise), `rest.quiet(until)`, `rest.hold(reason, until)` for programs (capped); leaf condition `rest.due` (Open when no activity is known); legal rest rules (`RestLaw`) read as data through the observance module. Waits for RB-1 (activity source interface), OB-2 (observance module) and PT-2.
- [ ] Only the person, in person, may start a break, switch to a stricter profile or set quiet time: a run, an AI or bot seat or a group never can (a group only offers a floor the person accepts). Kit row and mutant for it.
- [ ] RB-4: forms `rest.prompt` (variants note, overlay, overlay-locked) and `rest.settings`; texts as text objects; sounds and icons by shared name, never copied.
- [ ] RB-5: locked variant: Scaffold's shared save runs for every open document before the lock (what cannot be saved is kept as a draft, nothing is discarded); safety floors; an exit for assistive technology; if the save fails the lock degrades to the overlay for that break and says why. FULL review (it holds input).
- [ ] RB-6: group policy as a permit floor, accept flow, proof that nothing leaves the device (kit row and mutant). FULL review.
- [ ] Notifications: until a notification module exists the prompt form is the only channel.
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.
- [ ] Release caller (package build) once RB-3 has content.

Prepared with the help of an AI assistant (Claude).
