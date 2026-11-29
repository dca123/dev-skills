---
name: error-message-review
description: Use when writing or revising form validation, warnings, or application failure messages.
---

# Write error messages

Write for someone who knows the workflow but has hit an unfamiliar state. Tell them what interrupted the action and what they can do next.

Trace the action, its outcome, what the user can see or change, and which recovery works. Check shared copy everywhere it appears. A field message can rely on a label that a summary must name. Flag unverified recovery for review instead of putting it in the message.

## Validation and warnings

State the requirement or mismatch. Let the visible label and value supply context. If the fix is apparent, explaining the rule is enough; don't add example values the rule already implies ("must be a number", not "must be a number, such as 2"). Beside two editable dates, "End can't be before Start" identifies the problem without guessing which date is wrong.

Away from the field, as in a summary or list, start with the location as a short prefix, then the problem: "Failure Reason, Bird strike: “Hours flown” must be a number." Name a repeated item as the user would ("second Equipment fault"), never by position or internal terms like "entry".

Inline warnings can supply just the missing threshold when the value is visible. In a confirmation, name the value, the threshold, and what proceeding does if there is a consequence. A warning should not sound like a block.

## Helper text

Helper text explains what the screen can't show on its own. Add it in these cases, beside the control it explains:

- **The app prevents something.** A locked field, a disabled button, or a refused action says why where the user meets it. A control that does nothing without a reason is a defect.
- **A value isn't the user's to enter.** Say where it comes from, and where to change it if it can be changed.
- **A field is required for a reason its label doesn't carry,** such as another entry depending on it. Say the reason.
- **A rule spans several fields and no one field's marker can express it.** State it once, next to those fields.

Leave helper text out when the screen already makes the point, or when a validation message will name the problem at the moment it matters.

An illustration of the second case, not wording to copy: a read-only total shows "Sum of the line items above" so the user knows to edit the lines instead.

## Application failures

Anchor the message in what the user tried, either in the heading or at the start of the message. If their work may be at risk or its status is unclear, say what you can confirm. Distinguish work that didn't save, work that saved but isn't visible yet, and a save the app couldn't confirm. Then state what blocked or interrupted the action; don't make the user infer it from the fix. Finish with the fix or when and where they can safely resume. Use this order as a starting point, not a sentence template.

Put what an investigator needs in the error's metadata, not the message: the record IDs, the value that failed, what was expected, and why. Test it by asking whether someone with only the reported error could find the record and see why it failed. Carry the copy and the metadata on one error object: if the app's error class has no place for metadata, add a `meta` field to it rather than folding detail into the message, and check that the error reporter sends that `meta`.

## Recovery

Start from where the user is. Skip instructions for controls whose purpose is already clear on this screen. In the order the user will need them, give the details they must remember beyond this screen: any required preparation, the destination where recovery works, and the status or condition that makes the next action safe. Link to the destination if a direct link is available.

Use the terms the user knows from the workflow. Describe the state they need rather than how the app gets there: "once the updated settings are available in the app." Keep technical details that change what the user needs to do. Use the exact label for anything they need to recognize, and set it apart in plain text. If the user still needs to check the status, say "only if the status is 'Not received'" rather than writing as though the app confirmed it. Use the app's conventions; the message doesn't prescribe a component or style.

Reread the message in place. Cut anything the user doesn't need to understand what happened or take the next safe step.
