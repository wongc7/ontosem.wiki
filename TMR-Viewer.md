## Overview
The TMR Viewer allows users to render and view annotated TMRs as styled DOM elements with added interactivity using jQuery and general JavaScript.

![TMR Viewer Example](http://i.imgur.com/gwbhSvn.png)

### TMR Layout
Within the header of each TMR is the phrase index, TMR index, and the phrase itself. Each TMR occupies its own section, even if it comes from the same phrase as another TMR. This was the best solution since entities may differ between different interpretations. Each word occupies its own span element, which is used to bind different entities and colors where applicable. Phrase parsing is performed within `tmr.js`, where word and sentence boundaries are determined using punctuation and spaces. Along the right are additional controls ([see below](#Controls)).

Below the header are frames for each entity within the TMR. Each entity is headed by its unique identifier and can be highlighted alongside references to it in other frames, and the token from which it originated. This was used to assist users in tracking relations between entities and tracing them to their original words.

Below the header in each entity frame lie the attributes of that entity. Attributes are organized starting with _required attributes_, followed by _optional attributes_, and finally _auxiliary attributes_. This allows users to focus on the TMR with varying levels of technicality.

### Controls
At the top you can see the fixed toolbar. You can toggle _Optional Attributes_ (shown in a lighter grey font color) and _Auxiliary Attributes_ (shown in the same grey, and in italics). _HIDE/SHOW ALL_ will either collapse all TMRs into a minimized sentence-only view if any are visible, or expand all TMRs if all are already collapsed.

The _HIDE/SHOW_ button besides each TMR will toggle the collapsed/expanded view for that TMR. The _GOLD_ button will open a new window for the Gold TMR submission form. ([See below](#Gold TMR Submission) for additional details.)

Hovering over the header for an entity (e.g. _PHYSICAL-EXAM-1_) or its corresponding token (in this case, _gave_) will highlight that entity in a unique color, shared among all references to that entity within the TMR. Clicking any such element will keep the entity highlighted until clicked again. Multiple entities can be highlighted at once. If a token corresponds to multiple entities, the token will be appended with asterisks and each asterisk will correspond to one entity.

Additionally, if the lexical sense can be traced back to the lexicon, it is possible to click the identifier (the value to the right of _from-sense_) to view the corresponding lexicon entry. The entry must be found within `lexicon.js` in order to be viewed, and will be displayed as presented within the lexicon.

### Gold TMR Submission
![Gold TMR Submission Window](http://i.imgur.com/yYROOgk.png)

When you press the _GOLD_ button for a specific TMR, this window will appear. The JSONObject version of the TMR you request will be automatically inserted in the textarea. The TMR string can be edited manually if desired. Put the address of the database you wish to submit the TMR to and press _Submit_ to send it. The response from the database will be loaded into the same window.