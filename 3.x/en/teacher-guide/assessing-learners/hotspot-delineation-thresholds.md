# Hotspot delineation: pass thresholds

A *Hotspot delineation* question asks the learner to draw an outline over an image. The platform compares the learner's outline with the one you drew and computes three figures, as percentages of your outline:

* **Overlap**: how much of your outline the learner's outline covers.
* **Excess**: how much the learner's outline goes beyond yours.
* **Missing**: how much of your outline the learner's outline leaves out.

## Setting the thresholds

You decide when an outline is acceptable with three thresholds, each between 0 and 100:

* **Minimum overlap**: the overlap must be at least this value.
* **Maximum excess**: the excess must be at most this value.
* **Maximum missing**: the missing area must be at most this value.

An outline is *Acceptable* only when all three conditions are met; otherwise it is *Unacceptable*. A value equal to a threshold passes. 0 is a valid threshold (for example, no excess allowed at all).

The thresholds are saved for the question **in each test**: if you reuse the same question in another test, set its thresholds there too.

## Where the thresholds apply

Creating a delineation question requires a test with **direct feedback** and the scenario setting (`enable_quiz_scenario`) enabled on the platform.

The two question editors behave differently:

* **Legacy teacher form and legacy result rendering:** the thresholds are optional. An empty choice means "not set".
* **Vue question editor and Vue test player:** the editor always saves the three thresholds, and when a value is missing the player falls back to **minimum overlap 1, maximum excess 100, maximum missing 100**. With these defaults any outline that overlaps your outline by at least 1% is *Acceptable*.

## Questions without thresholds (legacy form and legacy result rendering)

"No verdict until thresholds are set" applies to the legacy form and the legacy result rendering only. If you leave the thresholds empty there, the question cannot validate attempts: the learner sees the three figures without a verdict and without green or red colours, and the test goes on normally, as if the question had no scenario (no failure routing).

In the list of the questions of a test (visible to teachers only), a delineation question without thresholds shows, directly under its title:

> Thresholds need to be set for the question validation to work.

The warning disappears once the thresholds are set. Learners never see it. Questions created in the Vue editor always have thresholds, so they do not show it.

## Copying a question

The thresholds belong to the question in one test. When a question is copied (question bank, import, course restore, copy action), its thresholds are **not** copied: the copy is "not set" and you must set the thresholds again.

## Does it change the score?

No. The points a delineation question gives are not changed by the verdict or by the thresholds.
