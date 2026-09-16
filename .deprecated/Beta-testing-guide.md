
## Installation of beta versions & how to revert back to release

> [!NOTE]
> HACS will always replace the entire integration folder during updates, so there will be no code leftovers from the previous version. All existing devices, entities, recorded data etc will remain, unless explicitly addressed by the code of the new version installed.

**If you want to try out the latest beta, please proceed as follows:**

- Go to HACS,
- search for **SAMSON TROVIS 557x** and open the integration,
- click the three-dot menu on the right, choose `Update information`,
- click the three-dot menu again and choose `Redownload`,
- a window will appear that lets you choose from all releases on GitHub,
- pick the topmost item marked `Pre-release`,
- choose `Download` and restart Home Assistant when asked to do so. Done.

You can revert back to the latest official release version the same way. Just pick the topmost **NON** pre-release item on the list.

> [!IMPORTANT]
> After installing the beta, in some cases HA will probably show you an update notice again. Do not install that offered 'update', as it will automatically revert back to the latest release version.