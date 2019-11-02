### - Why I can't see my language on the spellcheking menu?

You may have a partial install of the Gnome Platform Locales SDK. Try to run

`flatpak install --reinstall flathub org.Gnome.Platform.Locale//3.34`

### - I don't want the headerbar to hide while I'm typing

If you installed uberwriter through Flathub, edit

`~/.var/app/de.wolfvollprecht.UberWriter/config/glib-2.0/settings/keyfile`

and add at the end of that file 

`poll-motion=false`

If uberwriter is installed from other sources you can edit that option on DConf too
