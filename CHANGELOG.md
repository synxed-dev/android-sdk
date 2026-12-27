# Changelog

From 0.8.2, the first public version.

## 0.8.2

No change to the public API.

- **The advertising ID is held back in more cases,** in which the radio's server already passed it to no ad partner.
  Where GDPR applies, the TC string must give consent for Purposes 1, 3 and 4 (it was Purpose 1 alone), and GDPR now
  also applies wherever the radio says so for the player's country. GPP section IDs that name a US section (6 and up) or can't
  be read hold it back, with or without a GPP string, and so do a GPP string without them and a US privacy string that
  can't be read.
- **`setPrivacy` also reads `gppSid` with underscores** ("2_6"), the way consent tools store the section IDs. They were
  left out of the ad request before.
- **`setPrivacy` no longer hides a stored refusal.** Until now, any value you gave replaced all the stored ones. Now a
  stored US privacy string counts where you give none, and stored GPP values where you give neither a GPP string nor
  section IDs; section IDs alone never lift what the stored ones hold back. `gdprApplies = false` without a TC string of
  yours doesn't lift a stored "GDPR applies": the stored string then decides. The ad request carries these stored values
  too.
