If you're seeing this message, it means I'm editing this page RIGHT NOW! :)

# About
The AppLovin plugin is already VERY easy to use, but this module adds a few extra ease-of-use features:
 * Easy debug output (enable/disable detailed logging in one place).
 * **Change event listener at any time** (something you can't do with traditional AdMob setup).
 * Optionally show an ad immediately on a (first) load. This takes the guess work out of 'when' to show the first ad.
 * Optionally load new ads automatically after showing current ad.
 * Guaranteed to work as long as your IDs are valid (and you generated the project with 'EAT - Frameworks')


# Loading Module 
`local mod_applovin = require "scripts.mod_applovin"`


# Module Quick Reference
`mod_applovin.addID( key ) `

Register the unified key for you app.  All versions of your app use the same key.  Nice!


`mod_applovin.enableDebug( enable )`

Enables detailed logging for when you are scratching your head wondering, "What just happened there?"


`mod_applovin.setOption( optionName, value )`

Set the current value of an AppLovin / helper module option.
 * verboseLogging - Enable AppLovin's own verbose logging.
 * isIncentivized - Mark ad as incentivized (changes response details in listener event).
 * showOnFirstLoad - Optionally show an ad immediately after the first load (defaults to false).
 * loadOnInit - Optionally load an ad immediately after initialization completes (defaults to false).


`mod_applovin.getOption( optionName)`

Get the current value of an AppLovin / helper module option.



`mod_applovin.setListener( listener )`

Pass in a new listener (replaces old one).  This is very useful if you want to use different listeners on different scenes and/or if you want to remove a listener (pass in nil).


`mod_applovin.show( )`

Show an ad.


`mod_applovin.isLoaded( )`

Returns 'true' if an ad is loaded and ready to show.


`mod_applovin.load( )`

Load the next ad manually.


`mod_applovin.loadAndShow( )`

Load an ad if one is not already loaded, then show it immediately.

