# BareHaul privacy policy

Last updated: 31 December 2026

BareHaul is a free Windows app made by Prathap Dominicsavio. Version 1.0.0 was called TDM. This policy says what the app keeps on your PC and what it sends.

**In short:** BareHaul sends nothing to its maker. To do its job, it connects to the sites, proxies and torrent networks that your downloads need, and they can see your IP address. Your download list stays on your PC.

## What it keeps on your PC

BareHaul keeps these in `%APPDATA%\BareHaul`:

- your settings, including any proxy you set up and up to 10 folders you recently saved to
- your download list: links, file names, folders, sizes, dates and status, and any referring page, user name, password and cookies you entered for a download
- a copy of the details of each torrent in your list
- if BareHaul starts Tor for you, Tor's own working files

Passwords and cookies are encrypted with Windows for your account. The rest, including links and user names, is not encrypted. A finished download stays in the list until you remove it.

If you used the app when it was called TDM, BareHaul takes over the settings and download list from `%APPDATA%\TDM` and renames that folder. If it can't rename it, it keeps using that folder.

Downloads are saved in the folders that you choose. Unfinished downloads from websites have a name that ends in `.tdm`. Versions after 1.0.0 mark finished downloads as coming from the internet, so that Windows can warn you before you open them. The mark doesn't record the site.

## The clipboard

By default, BareHaul looks at text that you copy, to offer to download links. It does this on your PC only. A copied link isn't saved or sent unless you choose to download it. You can turn this off in the settings.

## What it sends, and to whom

**The maker:** nothing. BareHaul has no account, no advertising, no analytics, no crash reports and no update check.

**Download sites:** when you download a link, the site gets your IP address, the address of the file, and any referring page, cookies, user name or password you entered for that download. BareHaul names itself to sites as the Chrome browser unless you change that in the settings. If the site sends BareHaul on to another site, that one gets a request too. When BareHaul opens a secure (https) link, Windows may also contact the company that issued the site's certificate, to check that it is still valid.

**A proxy:** if you set one up, your downloads go through it, and it can see the sites you connect to. For torrents, the DHT network and some trackers (the ones that use UDP) are still contacted directly, not through the proxy.

**BitTorrent:** if you add a torrent or magnet link, BareHaul contacts that torrent's trackers and other people who are sharing the same torrent. They can see your IP address, which torrent it is and how much of it you have. BareHaul also uploads parts of the torrent to them, and by default goes on until it has uploaded as much as you downloaded. By default it also uses the public DHT network to find people, which shows your IP address and the torrent's identifier to computers on that network. If a torrent lists no trackers, BareHaul asks a few well-known public ones. Once BareHaul has a torrent's details and they mark it as private, it doesn't use the DHT or those public trackers. You can turn off the DHT and uploading after the download in the settings.

**Tor:** links that end in `.onion`, and any download you choose to send through Tor, go through the Tor network, which hides your IP address from the site. Torrents sent through Tor don't use the DHT or accept incoming connections.

These sites, services and people handle what they receive under their own policies, and BareHaul can't control that.

## How to delete it

Remove a download from the list to delete what BareHaul keeps about it, or use **Clear completed** to remove all the finished ones. To remove everything, close BareHaul and delete the `%APPDATA%\BareHaul` folder, and `%APPDATA%\TDM` too if this app still uses it or you ran version 1.0.0. Your downloaded files stay where they are. If you made BareHaul the app for magnet links and torrent files, the Windows registry entries for that stay until you choose another app or remove them.

## Children

BareHaul isn't aimed at children, and it doesn't ask anyone for their age or other personal details.

## Where you got the app

If you download BareHaul from GitHub, through winget or from the Microsoft Store, those services handle your data under their own privacy policies.

## Changes to this policy

If BareHaul starts to handle data differently, this page will be updated before or together with that version, and the date at the top will change.

## Contact

Questions about privacy in BareHaul: open an issue at https://github.com/Prathapdom/TDownloadManager/issues. Issues are public, so please leave out anything private.
