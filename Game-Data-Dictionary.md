This page will house explanations and notes about classes and methods in the original game code. Contributions are welcome, simply create a pull request!

# (No namespace)
A majority of the game's classes don't have a namespace, so they end up in the root of the assembly. Please don't do this in your own code.

## EGOgiftAttachRegion (enum)
Used along with EGOgiftAttachType to determine which slot an EGO gift appears on.
Contains the following values:

* HEAD
* EYE
* MOUTH (These gifts use an additional attachType value to differentiate between MOUTH1 and MOUTH2)
* HAIR (Helmet)
* RIGHTHAND (These gifts use an additional attachType value to differentiate between HAND1 and HAND2)
* BODY_UP (Brooches)
* RIBBORN (Neckwear)
* RIGHTCHEEK
* FACE
* BACK (Right Back)
* HEADBACK (Used for Plague Doctor's blessing)
* BACK2 (Left Back)
* MASK (Not used)
* LEFTHAND (Not used)

## EGOgiftAttachType (enum)
Used along with EGOgiftAttachRegion to determine which slot an EGO gift appears on.
Contains the following values:

* ADD (The majority of gifts will have this attach type)
* REPLACE (The "2" slots use this attach type)
* SPECIAL_ADD (Used for temporary abnormality effects, specifically Snow Queen's icicle and Plague Doctor's blessing)

