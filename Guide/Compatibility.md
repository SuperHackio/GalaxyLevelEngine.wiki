Below are sections regarding other modifications to SMG2 that have compatibility with the Galaxy Level Engine.


> *Note: The GLE developer(s) are not responsible for intentionally making sure that the GLE works with third party additives. This page merely documents what has been tested.*


# Super Mario Galaxy 2 Frames Per Second Counter Layout
GLE is compatible with the [SMG2 FPS Counter Layout](https://github.com/SuperHackio/SMG2-FPSCounterLayout) with no additional setup needed.

---

# Super Mario Galaxy 2 Classic Controller
GLE is compatible with the [SMG2 Classic Controller mod](https://www.youtube.com/watch?v=KNAMVv-4W4g) with no additional setup needed.

---

# Super Mario Galaxy 2 Project Template
GLE is compatible with the [SMG2 Project Template](https://github.com/SunakazeKun/SMG2-Project-Template), up to "Summer update".<br/>
There are some things to keep in mind though:
- The GLE files overwrite PT files where applicable.
- The Project Template's Power Star Color system does not do anything, as the GLE expects star colours to be handled by a different field in ScenarioData.bcsv. See [Power Stars](Power-Stars) for more information.

GLE even enhances some of the objects that the SMG2 Project Template adds.
- `SuperSpinDriverGreen` is compatible with the GLE's new SW_B functionality. See [SuperSpinDriver](Objects#superspindriver) for more information.

> *Note: These enhancements do not require any special additions in order to function.*

---

# Syati
GLE is compatible with code generated with [Syati](https://github.com/SunakazeKun/Syati), **but only if you avoid changing anything that the GLE touches**.

The space used for the Syati loader is not used by the GLE, so there is no need to worry about that.

---
