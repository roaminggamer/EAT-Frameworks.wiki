If you're seeing this message, it means I'm editing this page RIGHT NOW! :)

# About
This module is designed to make it easier for you to show 'AdMob Banner' ads specifically (Interstitials are WIP).  It provides these features:
 * Register IDs in one place.
 * Simple initialization (automatically selects right ID if provided in registration step.)
 * Easy Debug and Test Mode Configuration
 * (programmable) Auto-retry if show-ad fails
 * **Change event listener at any time** (something you can't do with traditional AdMob setup).
 * Guaranteed to work as long as your IDs are valid (and you generated the project with 'EAT - Frameworks')


# Loading Module 
`local mod_admob = require "scripts.mod_admob"`


# Module Quick Reference
`mod_admob.addID( OS, appID [, adType[, bannerPosition] ] ) `

Register an _appID_ for the specified _OS_ (android, ios).  Optionally specify an _adType _(only "banner" for now) and a _bannerPosition_ ("bottom" or "top").  


`mod_admob.setOption( optionName, value )`

Set one of the AdMob boolean options ( tagForChildDirectedTreatment or is_designed_for_families)


`mod_admob.getOption( optionName )`

Get the current value of an AdMob option.


`mod_admob.init( [ listenter [ , adType ] ] )` 

Initialize AdMob (you only do this once).  Optionally pass in a reference to a _listener_.  Also optionally specify an _adType _(only "banner").


`mod_admob.loadInterstitial( )`

Not working right now.


`mod_admob.show( [ adType [ , retries ] ] )`

Show an ad. Just call with no arguments for now.


`mod_admob.hide( )`

Hide the current AdMob banner ad.


`mod_admob.enableDebug( enable )`

Enable/Disable debug messages. Turn on debug messages to get more info in your logs.


`mod_admob.setTestMode( isTestMode )`

Enable/Disable Test Mode.  **NOTE: By default the module starts in test mode.  You must disable this to release for production.  I did this to protect you since Google doesn't like to see testing done with test mode off.**


`mod_admob.setListener( listener )`

Pass in a new listener (replaces old one).  This is very useful if you want to use different listeners on different scenes and/or if you want to remove a listener (pass in nil).


`mod_admob.setMaxRetries( retries )`

By default, the module will try to load and show a banner three times before it gives up.  You can adjust the retry count with this function.


`mod_admob.setRetryTime( time )`

By default, retries wait 100 ms before trying again.  You can adjust that duration here.

