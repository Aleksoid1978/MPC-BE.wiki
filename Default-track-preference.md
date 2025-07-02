# The algorithm works with track names, which are displayed by clicking the AUD and SUB buttons.

Separators - **space**.

Logical and - **+ (plus)**.

Negation - **! (exclamation mark)**.

**[fc]** - short for forced.

**[def]** - short for default.

**[off]** - written at the end of the matching string to avoid showing subtitles for which the search patterns did not work.

You can also indicate entire phrases by putting them in **"" (quotes).**


## Examples:
**rus eng ger** - a track with **rus** or **eng** or **ger** in its name will be selected.

**rus+vlad** - will be selected if there are both **rus** and **vlad**.

**rus+!vlad** - **rus** will be selected but only if there is no **vlad**.

**"Voiceover from NTV+"** - selected if there is **Voiceover from NTV+**.

If nothing is found and there is no mention of default/forced in the list, then default or forced will be selected.

## Disabling subtitles:
Starting with version **1.6.6.102**, the ability to not display subtitles has been added - to do this, you need to add **[off]** to "Track Priority -> Subtitles".
In this case, if no matches are found among the subtitles, then no subtitles will be displayed after opening.
From version **1.6.7.98** - **[off]** will not be used if the "Always use external subtitles as primary" option is used and these same external subtitles are present.