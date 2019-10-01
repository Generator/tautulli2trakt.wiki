##### Q: Can i use this script on Docker? 
**A:** For now only works with containers with `jq` installed like [linuxserver/tautulli](https://hub.docker.com/r/linuxserver/tautulli).

#### Q: I have more users, how can i sync only my profile?  
**A:** Create a new condition on notification agent script Settings: `Script Settings` > `Conditions`  
`User` | `is` | `<user>`  

**Note:** If you haven't set a _Friendly Name_ use **User Email** for the condition  
See [Custom Notification Conditions](https://github.com/Tautulli/Tautulli-Wiki/wiki/Custom-Notification-Conditions)

#### Q: Can i pull my watch history from Trakt.tv to Tautulli?  
**A:** No, _tautulli2trakt_ only syncs one way (Tautulli to Trakt.tv)

#### Q: Can i push all my Tautulli watch history to Trakt.tv?  
**A:** No, only when triggered by Tautulli Notification Agent.

#### Q: What's the difference of this script and the plugin or other Trakt.tv scrobbler?  
**A:** The plugin **[Plex-Trakt-Scrobbler](https://github.com/trakt/Plex-Trakt-Scrobbler)** is unmaintained and no longer works on ARM, and soon can stop working on all systems.  
[**Plaxt**](https://plaxt.astandke.com/) (and similar) requires webhooks, only available to Plex Pass users.

#### Q: tautulli2trakt is no longer scrobbling/updating my media, how can i check if it's working?  
**A:** Make sure `tautulli2trakt.data` (located on script path) is writable by Tautulli. If Tautulli is running with it's own user change the file owner `chmod <tautulli username> tautulli2trakt.data`.

#### Q: How can i uninstall tautulli2trakt?  
**A:** Run `tautulli2trakt.sh --reset`. Or manually `rm tautulli2trakt.sh tautulli2trakt.conf tautulli2trakt.data`, revoke access https://trakt.tv/oauth/authorized_applications and remove the application API https://trakt.tv/oauth/applications
