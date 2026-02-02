# Submission: [Your Name]

## Time Spent

Total time: **5h** (approximate)

## Ticket Triage

### Tickets I Addressed

List the ticket numbers you worked on, in the order you addressed them:

1. **CFG-142**: Fixed incorrect price after rapid option changes. The price calculation was affected by async race conditions. I updated the hook so only the latest request can update the price, preventing stale values.
2. **CFG-148**: Fixed crash when deselecting dependent add-ons by avoiding state mutation (splice).
3. **CFG-143**: Added cleanup for resize event listener to prevent potential memory leak.

### Tickets I Deprioritized

List tickets you intentionally skipped and why:

| Ticket  | Reason                                                                                                                                       |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| CFG-146 | A cosmetic issue related to the time zone and date of project creation. Lower priority compared to failures and price accuracy.              |
| CFG-147 | A problem with the encoding of sharing links was noted, but it was considered less of a priority than fixes related to core stability.       |
| CFG-149 | UI polish (loading indicator). Not blocking functionality.                                                                                   |
| CFG-150 | [Visual issue on mobile. Lower priority compared to functional bugs.]                                                                        |
| CFG-151 | UX improvement for error messages. Deferred to focus on critical bugs.                                                                       |
| CFG-152 | Improving accessibility requires significant changes to the user interface and testing. This is not possible within the specified timeframe. |
| CFG-153 | [Large feature that would require significant UI and state changes. Not realistic to complete within the given time.]                        |
| CFG-155 | [Dark mode needs design and styling work across the whole component. I focused on bug fixes first.]                                          |
| CFG-157 | [UX improvement, but not blocking core functionality like crashes or pricing.]                                                               |
| CFG-156 | React key warnings. Small cleanup task but deprioritized behind functional issues.                                                           |

### Tickets That Need Clarification

List any tickets where you couldn't proceed due to ambiguity:

| Ticket          | Question                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| CFG-144/CFG-145 | These tickets conflict (remove Quick Add vs add shortcut). I wasn’t sure which direction to take without product clarification. |
| CFG-154         | Discount behavior is unclear (50+ vs 51+). Needs confirmation of intended pricing rules.                                        |

---

## Technical Write-Up

### Critical Issues Found

Describe the most important bugs you identified:

#### Issue 1: Price shows wrong value after rapid option changes

**Ticket(s):** CFG-142

**What was the bug?**

On initial load (with a preloaded configuration), the total price sometimes stayed at $0.00, even though a configuration was already selected. Later, when changing options quickly, the displayed price could also become incorrect.

**How did you find it?**

After starting the project locally, I noticed that the price was sometimes $0.00 even when a configuration was already loaded. I added a console log when the project loaded and another one near the price display in the UI to compare values. This showed that price data was being calculated. At this point I researched the issue and learned about async race conditions, which matched what I was seeing in the logs.

**How did you fix it?**

I updated the price calculation hook to track the latest request and ignore older responses. Now only the most recent async call can update the price and loading state. I also moved isLoading updates inside this check to avoid flickering caused by outdated requests finishing later.

**Why this approach?**

After learning about race conditions, I looked into common solutions and chose a request-tracking approach because it required minimal changes and worked well with the existing mock API. I also considered cancelling requests, but this was not supported in the current setup.

---

#### Issue 2: Crash when deselecting "Include Packaging"

**Ticket(s):** CFG-148

**What was the bug?**

The configurator could crash when a required option (like “Include Packaging”) was disabled while a dependent add-on was still selected. This could lead to an invalid configuration state and runtime errors.

**How did you find it?**

I was not able to consistently reproduce the crash in the browser. However, after reviewing the reproduction steps and inspecting the related code, I noticed that dependent addons were being removed using "splice", which directly mutates React state. This can lead to inconsistent state and matched the reported error behavior.

**How did you fix it?**

I replaced the mutable update with an immutable state update using filter, ensuring that dependent add-ons are safely removed when their required option is disabled.

**Why this approach?**

Immutable state updates are recommended in React and help avoid subtle bugs related to stale or inconsistent state.

---

#### Issue 3: App becomes sluggish after extended use

**Ticket(s):** CFG-143

**What was the bug?**

The application could become slower over time.

**How did you find it?**

I tried to reproduce the performance issue locally by using the app for several minutes, but I couldn’t consistently observe the slowdown. I then reviewed the related code and noticed that the resize event listener was added in a useEffect without a cleanup function.

**How did you fix it?**

I added a cleanup function to remove the resize event listener when the component unmounts. This ensures that only a single listener is active and prevents potential memory leaks.

**Why this approach?**

Adding proper cleanup in useEffect is a standard React pattern.

---

### Other Changes Made

Brief description of any other modifications:

No additional changes outside of the bug fixes described above.

---

## Code Quality Notes

### Things I Noticed But Didn't Fix

List any issues you noticed but intentionally left:

| Issue                                                              | Why I Left It                                                                                 |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| Large ProductConfigurator component                                | Would require a bigger refactor beyond the timebox                                            |
| Share URL edge cases                                               | Deprioritized to focus on stability                                                           |
| Technical error codes shown to users                               | Would require a bigger refactor beyond the timebox                                            |
| useDebouncedPriceCalculation hook                                  | Contains stale closure issues but is currently unused. Left unchanged to stay within timebox. |
| Some useEffects depend on derived state (currentConfig) indirectly | Out of scope for this task.                                                                   |

### Potential Improvements for the Future

If you had more time, what would you improve?

1. Split the main ProductConfigurator into smaller, more focused components.
2. Replace technical error codes with user-friendly messages.
3. Improve accessibility (keyboard navigation and focus handling).

---

## Questions for the Team

Questions you would ask in a real scenario:

1. Should Quick Add be removed or enhanced for the demo?
2. What is the intended quantity discount threshold (50+ vs 51+)?
3. Are there guidelines for user-facing error message copy?

---

## Assumptions Made

List any assumptions you made to proceed:

1. Stability and pricing correctness were higher priority than UX polish.
2. Mock API behavior reflects production async patterns.

---

## Self-Assessment

### What went well?

I was able to identify and fix critical bugs, especially related to async behavior and React state handling, and learned about race conditions during the process.

### What was challenging?

Working with such a large, monolithic component was challenging. In my learning and previous React projects, I usually split logic into smaller components, so understanding and navigating an ~800-line file took some time. It was also challenging to follow how multiple useState hooks interacted with each other, especially for shared configuration state like selections, add-ons, and pricing.

The simulated API delays made debugging harder, because issues didn’t always happen consistently. At first, I didn’t know what an async race condition was, so I needed to research the topic before understanding why the price behaved incorrectly.

### What would you do differently with more time?

With more time, I would refactor the main component into smaller, more focused components to improve readability and maintainability. I would also prioritize accessibility improvements and user-friendly error messages, and spend more time testing edge cases around configuration changes.

---

## Additional Notes

Anything else you want us to know:

My commercial experience so far has mainly been with Vue, while I’ve been learning and practicing React in personal projects. I was used to larger features being split into smaller components and managed with a central store, so working with a single large React component using multiple useState hooks was a different approach for me, but it helped me better understand how local state and async logic interact in React.
This was also my first time working with this type of submission template, so I focused on being clear and honest about my debugging process and decisions.
