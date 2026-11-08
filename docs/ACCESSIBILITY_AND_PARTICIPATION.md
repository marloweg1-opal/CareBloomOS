# Accessibility, Care, and Meaningful Participation

**Status: creative direction and participation commitment; not a claim of accessibility certification or a finished release.**

CareBloomOS seeks a computer experience with color, character, warmth, and wonder. Care is not meaningful if an interaction only works for people who can see, hear, move, read, or communicate in one prescribed way. Joy should be an invitation, not an admission test.

**Recognizing an attempt to communicate is not the same as making meaningful participation possible.** People must be able to express preferences, understand what a tool is doing, make choices, and remain in control.

## What is available today

The public repository introduces the project's imaginative world, Carestone Bearers, visual and interaction concepts, and technical direction involving Windows, Wallpaper Engine, Rainmeter, and custom assets. The work is evolving; the repository is not a finished, downloadable operating system or a verified end-to-end accessible desktop product.

Its visual direction can be explored through available documentation and imagery. That is not equivalent to providing every person a usable version of its proposed functions.

## Who can encounter barriers today

- **People who cannot reliably access visually presented content**, including some screen-reader and low-vision users: equivalent descriptions, nonvisual navigation, and assistive-technology interoperability have not been comprehensively established.
- **People sensitive to motion, flashing, layered visual activity, or high visual complexity:** an animated and atmospheric design requires alternatives and individual control, not a demand that everyone tolerate the default presentation.
- **People who communicate or operate software through switches, voice control, AAC, or unconventional input:** these paths have not been comprehensively validated against the proposed interactive interfaces.
- **People without a compatible Windows system, required applications, hardware resources, or technical help:** current dependencies can prevent practical access even when the creative vision is understandable.
- **People who need more than pleasant presentation to accomplish actual tasks:** an accessible-looking visual is not proof of a functional, independent interaction.

These are limits of the project as currently implemented, shared, or tested. They do not establish limits on anyone's ability, creativity, or wish to participate.

## How care informs design

- Name the people and modes of participation a proposed feature does not yet support, without blame or treating people as defects.
- Distinguish a visual concept, prototype, partial implementation, and tested accessible workflow.
- Keep information and functional controls available without depending exclusively on color, animation, symbolism, or lore.
- Make alternatives and individual preferences part of the design conversation. Care should expand agency, not impose one correct way to experience a world.
- Invite participation from people who encounter barriers, with room to decline involvement or sharing private circumstances.
- Protect CareBloomOS's joyful, approachable identity while being precise about real usability.

## Future directions

Potential work includes readable text alternatives, reduced-motion and lower-complexity states, keyboard and assistive-technology testing, accessible functional counterparts to visual interfaces, and flexible ways to communicate decisions. These are directions to investigate with relevant participants, not features claimed to be complete today.

CareBloomOS is distinct from [Journey](https://github.com/marloweg1-opal/Journey). Journey may help steward provenance and permissions; it does not own CareBloomOS's creative canon, and an integration example does not establish a complete runtime.

**The boundaries of this program are not the boundaries of human possibility. Participation is the blessing.**

## Accessibility feature disclosure and task-based verification (November 2026)

Inspired by Apple's Accessibility Nutrition Labels, this project will maintain a **feature-by-feature disclosure** rather than treating an accessibility statement as proof of usability. Apple's App Store labels are a reference framework, not a certification or a claim that this project qualifies for an App Store label.

| Access feature | Current public evidence | Required verification before claiming support |
| --- | --- | --- |
| Screen reader / VoiceOver-equivalent on supported platforms | Not comprehensively verified | Navigate, understand, operate, and recover from every common workflow using a screen reader alone; verify focus order, names, roles, status and error announcements. On Windows, test applicable Windows screen readers rather than assuming Apple VoiceOver applies. |
| Voice control / speech input | Not comprehensively verified | Complete common workflows using voice commands alone, including approval, refusal, correction and recovery. |
| Larger text (including 200% scaling) | Not comprehensively verified | Test text scaling without clipped controls, hidden actions or lost content. |
| Dark interface | Visual presentation is not equivalent to verified accessibility | Verify functional readability and contrast in both dark and light presentations where offered. |
| Differentiate without color alone | Not comprehensively verified | Every essential state, warning and permission must also have text, shape, or another perceivable indicator. |
| Sufficient contrast | Not comprehensively verified | Measure text and control contrast against applicable WCAG criteria, including focus indicators. |
| Reduced motion | Not comprehensively verified | Honor reduced-motion preferences; retain equivalent meaning and functionality without nonessential animation. |
| Captions | Not comprehensively verified for any applicable media | Caption meaningful speech and relevant sounds in instructional or interactive media. |
| Audio descriptions / nonvisual equivalents | Not comprehensively verified for applicable visual media | Provide descriptions or equivalent access to essential visual information. |
| Keyboard, switch and alternative input | Not comprehensively verified | Complete common workflows without a pointer; verify focus visibility, logical order and absence of traps. |

**Disclosure statuses:** Verified (with date, platform, version, assistive technology and tested tasks); Partial (state exactly which tasks work and fail); Untested; Not supported; Not applicable (with reason). No feature is promoted to Verified merely because an OS setting exists or an isolated control responds.

**Task-based acceptance:** For each release, enumerate common tasks, then test each relevant access mode *alone*, including onboarding, navigation, completing the primary task, reviewing and correcting mistakes, refusing or cancelling, understanding errors, and recovering safely. Record barriers, workarounds, affected participation, evidence and owners. Less common but important tasks must also be tracked; the label-style common-task threshold is a floor, not the whole accessibility commitment.

**Presentation independence:** Accessibility preferences adjust presentation and interaction without replacing the project's chosen visual identity or theme. Do not force a separate 'accessibility theme'. Provide accessible equivalents that preserve agency and meaning.

**Release discipline:** This section documents criteria and unknowns, not implementation. Keep production changes, deployment and permissions behind their existing acceptance and approval gates. Collect no disability or health information as a prerequisite for reporting an accessibility barrier.
