## Can I have both RESTED and RESTED APS installed at the same time?

Unlike with the original RESTClient-APS, WebExtensions API guarantees that data is separated between RESTED and RESTED-APS. You should have **no problem** running both of them at the same time in any supported browser.

## How do I clear settings and persistent data for this extension?

Sometimes it's necessary to reset state of RESTED APS extension to defaults. To do that, preferences and SQLite database need to be removed.

* This will wipe **all data that is related RESTED APS**, such as: request history, collections and options.

Perform the following steps:
- Open RESTED APS tab
- Open developer console (via `F12` key)
- Type: `chrome.storage.local.clear()` and press `Enter`
- This clears data synchronized to the cloud: `chrome.storage.sync.clear()`

All stored data is now cleared.

## Are there any plans to support compatibility for older browsers?

No, that is not and most likely will never be planned. You should not use obsolete browsers (any software, actually).

If you are an **administrator** at an enterprise, extended support releases of Chrome and Firefox are for you.

If you are an **individual**, I suggest using `stable` release channels.

## Are there any plans for a similar extension for Google Chrome?

Not at that time. My humble opinion on this is that Chrome can not be considered a good browser.

If someone wants to make that happen, I will gladly provide any information that may help in developing such an extension.

## Why do you have `Username` and `Password` fields on APS panel? It seems to work fine without them.

It only works fine because authentication is disabled for OA API (that is usually done on testing environments, unlike the picture below, host whitelist is also enabled when that is the case):

[[img/oa-api-noauth.png]]

_It is always better to have this feature and not need it than need it and not have it_.

## Why is auto-refresh mode set to 25 minutes by default? Why not 20, 15 or 7.5 minutes instead?

That is because APS token expires every `30` minutes by default and therefore slightly lower timeout was chosen here. [Read more about it here](http://kb.odin.com/en/124302).
