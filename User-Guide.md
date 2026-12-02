# PlutoTVCockpit User Guide

PlutoTVCockpit (PTV) brings [Pluto TV](https://pluto.tv) to your Enigma2 receiver:

- **Live TV**: Pluto TV's channels as normal Enigma2 bouquets, with programme guide (EPG) and picons.
- **Video on Demand (VoD)**: browse and play Pluto TV's movies and series from a menu.
- **Recording**: instant and timer recordings of live channels, like any other channel.

![Live TV](pluto1.jpg)

## Contents

1. [Installation](#installation)
2. [First steps](#first-steps)
3. [Live TV](#live-tv)
4. [Video on Demand](#video-on-demand)
5. [Recording and timeshift](#recording-and-timeshift)
6. [Settings](#settings)
7. [Available countries](#available-countries)
8. [Files and locations](#files-and-locations)
9. [Troubleshooting](#troubleshooting)

---

## Installation

Install the package `enigma2-plugin-extensions-plutotvcockpit` by following this procedure:
[Installation](https://opencockpit.github.io/PlutoTVCockpit)

Restart Enigma2 after installing or updating the plugin.

## First steps

1. Open **PlutoTVCockpit** from the plugin browser.
2. Press **MENU** and choose your **VoD country** (see [Settings](#settings)). Save with **GREEN**; if you changed the country, the bouquet is created at this point and you can skip the next step.
3. Back in the main screen press **GREEN** (*Create Live-TV Bouquet*). The plugin downloads the channel list, the guide and the picons and adds a bouquet called **Pluto TV Cockpit (&lt;country&gt;)** to your TV channel list.
4. Leave the plugin and zap to the new bouquet.

The bouquet is then kept up to date by itself, see [Live TV](#live-tv).

There is a second entry, **Download PlutoTV bouquets, picons and EPG**, in the extensions menu. It runs the same update without opening the plugin.

## Live TV

Live channels are normal Enigma2 services. Pick them from the channel list, use the guide, set zap timers, record them.

### Bouquets and countries

You can have up to **five Live-TV bouquets**, each for a different country, so you can mix, say, German and US channels. In the settings you choose a country for *Live-TV bouquet 1*; the entry for bouquet 2 appears once bouquet 1 is set, and so on. Each country gets its own bouquet, named **Pluto TV Cockpit (&lt;country&gt;)**.

Within a bouquet the channels are grouped by Pluto TV's categories (News, Movies, Kids, ...).

### Keeping the bouquet up to date

- The bouquets, guide and picons are **rebuilt automatically every 5 hours**.
- Press **GREEN** in the plugin at any time to update right away. With several countries selected you can update **All** or a single one.
- The line *Live-TV Bouquet last updated* at the bottom of the main screen shows when the last update ran. If it says *needs updating*, press **GREEN**.
- Changing the VoD country or a bouquet country in the settings starts an update when you save. So does changing the Stream source while *Stream proxy* is off (the bouquet then holds the addresses of the source).
- A country that returns no channels (Pluto TV not available there, or geo-blocked) is skipped. An update started from the plugin tells you; the automatic one only logs it.

### Stream source and stream proxy

Two settings decide how the channels are played. They are independent of each other.

The setting **Stream source** chooses where the streams come from. With *Stream proxy* off, the bouquet holds the addresses of the source and is rewritten when you save the change; with the proxy on, the proxy looks the address up when a channel starts. If channels still play from the old source, update the bouquet.

| Source | Description |
|---|---|
| **Stitcher** | Pluto TV's own servers. The plugin signs in for you with a token of its own. |
| **JMP2** | Uses the jmp2.uk redirect service. |

The setting **Stream proxy** (on by default) chooses how the stream of the source reaches Enigma2:

- **On:** the channels are played and recorded through the stream proxy (StreamProxyCockpit) on the receiver. It looks the address up when you start a channel, combines channels where picture and sound arrive as separate streams, keeps the ad breaks from disturbing playback and recordings, and lets several recordings of the same channel share one connection.
- **Off:** the bouquet holds the address of the source, which Enigma2 plays and records like any other IPTV stream.

The bouquet of each proxy setting is kept, so switching it is quick. A bouquet that does not exist yet, or is older than 5 hours, is generated.

### Programme guide (EPG)

The guide is loaded with the bouquet and refreshed with every update. The setting **Guide duration** chooses how many hours of it are fetched, from 4 to 28 in steps of 4 (24 by default). Pluto TV has about 28 hours of guide; a longer guide is more data to download and import, so the update takes longer. A change applies from the next update. The guide needs the **EPGImport** plugin; if that is missing, channels update fine but the guide stays empty.

### Picons

Pluto TV's channel logos are downloaded as picons. The setting **Picon type** decides how they are named:

- **service name** (default): works even if the service reference changes, and is shared by channels with the same name.
- **service reference**: one picon per service.
- **None**: no picons.

### Using the channel list outside Enigma2

Each update also writes an **M3U playlist** and an **XMLTV guide** per country into the data location (see [Files and locations](#files-and-locations)). The playlist addresses point to the proxy on the receiver itself (`127.0.0.1`), so they only work on the receiver, not from other devices.

## Video on Demand

Open the plugin to browse Pluto TV's on-demand library for your chosen country.

![Video on demand](pluto2.jpg)

The menu has three levels: **category → movie or series → season → episode**. For a movie you see a poster, the age rating (FSK), the length and the description; for a series you see the number of seasons.

Instead of by category you can also see all titles in one list, sorted alphabetically (**TEXT**, see below). A title that is in several categories is listed once. Series work as in the category view: **OK** opens the seasons, and a season opens its episodes.

| Key | Action |
|---|---|
| **OK** | Open a category, series or season; start a movie or episode |
| **TEXT** | Switch between the category view and the list of all movies. The button bar shows the view you switch to (*Movie view* / *Category view*). |
| **EXIT** | Go back one level; leave the plugin at the top level |
| **BACK / PREVIOUS** | Go back one level |
| **GREEN** | Create or update the Live-TV bouquet |
| **YELLOW** | Look up the selected title in TMDb or IMDb (only shown if one of those plugins is installed) |
| **BLUE** | Temporarily show the VoD list of another country |
| **MENU** | Open the settings |
| **RED** | Same as EXIT |

Notes:

- *Change country* (BLUE) only affects the current visit. To change it permanently use the **VoD country** setting.
- Switching the view (TEXT) always returns to the top of the chosen view. The plugin opens in the category view each time, and it keeps the chosen view when you change the country.
- A series with just one season skips the season level.
- The list shows how far you have watched a title. Playback always starts at the **beginning**; resuming at the last position is not available for Pluto TV's on-demand streams.
- With the setting **Record VoD while playing** (on by default) a title is recorded to a temporary file in your movie folder while it plays, and the file is played. That way Enigma2's skip and rewind functions work over the whole title. Press **RECORD** in the player to keep it: the recording then goes on to the end of the title when you leave the player. Otherwise the file is deleted when you leave. With the setting off, or if the recording cannot be started, the stream itself is played, which can only be rewound about two minutes and not skipped ahead in.
- If a country shows *There is no data for ...*, Pluto TV is not available there or blocks your address.

## Recording and timeshift

Live channels can be recorded like any other channel.

- **Instant recording**: press the record key while watching.
- **Timer recording**: set a timer from the guide or the timer menu.
- **Several recordings at once** work, also while you watch something else. Recordings of different channels are independent; recordings of the *same* channel share one connection. The plugin uses up to four separate Pluto TV connections at the same time.
- Recordings are normal `.ts` files in your movie folder and appear in your movie list.

Timeshift (pause live TV) works if you use the TimeshiftCockpit plugin and have enabled it. Pluto TV channels are supported.

## Settings

Open the settings with **MENU** in the plugin.

![Settings](pluto3.jpg)

| Setting | Meaning |
|---|---|
| **VoD country** | Country of the on-demand library. *Local* uses your own address. |
| **Live-TV bouquet 1 ... 5** | One country per bouquet; leave at *None* for no bouquet. The next entry appears once the previous one is set. |
| **Stream proxy** | Play and record through the stream proxy (on by default) or hand the address of the source to Enigma2. |
| **Record VoD while playing** | On by default. Record a VoD title to a temporary file in your movie folder while it plays and play the file, so skipping and rewinding work over the whole title; RECORD keeps it, otherwise it is deleted when you leave the player. Off: the stream is played. |
| **Stream source** | Where the streams come from: Stitcher or JMP2. With *Stream proxy* off the bouquet is updated when you save a change. |
| **Guide duration** | How many hours of programme guide are fetched: 4 to 28 hours in steps of 4, 24 by default. A longer guide takes longer to update. Applies from the next update. |
| **Picon type** | Picon naming: service name, service reference, or none. |
| **Automatic update check** | Check for a newer version of the plugin and of StreamProxyCockpit when the plugin is opened. If there is one, you are asked whether to install it (both together if both have one). |
| **Data location** | Where the M3U and XMLTV files are stored (default `/etc/enigma2`). |
| **Log level** | How much the plugin writes to the debug log. Use *DEBUG* only when you look for a problem. |

Buttons in the settings screen:

| Key | Action |
|---|---|
| **LEFT / RIGHT** | Change the selected setting |
| **GREEN** | Save. If a country changed (or the Stream source with *Stream proxy* off), the bouquet is updated first. |
| **YELLOW** | *Remove picons* (shown only when picons exist) |
| **BLUE** | *Remove Live-TV Bouquet* (shown only when a Pluto TV bouquet exists). This also stops the automatic update. |
| **EXIT / RED** | Leave; asks first if you changed something |

To remove the plugin's content completely, use BLUE and YELLOW first, then uninstall the package.

## Available countries

Choose a country when Pluto TV is not available at your location, or to see another country's channels. The plugin tells Pluto TV that you are in that country.

| Code | Country | Code | Country | Code | Country |
|---|---|---|---|---|---|
| ar | Argentina | ec | Ecuador | pa | Panama |
| at | Austria | es | Spain | pe | Peru |
| au | Australia | fi | Finland | py | Paraguay |
| bo | Bolivia | fr | France | se | Sweden |
| br | Brazil | gb | United Kingdom | sv | El Salvador |
| ca | Canada | gt | Guatemala | us | United States |
| ch | Switzerland | hn | Honduras | uy | Uruguay |
| cl | Chile | it | Italy | ve | Venezuela |
| co | Colombia | mx | Mexico | | |
| cr | Costa Rica | ni | Nicaragua | | |
| de | Germany | no | Norway | | |
| dk | Denmark | do | Dominican Republic | | |

*Local* (the default for the VoD country) does not change the address Pluto TV sees. Which content a country offers is decided by Pluto TV and changes over time; some channels and titles only work in their own region.

## Files and locations

| What | Where |
|---|---|
| Live-TV bouquet | `/etc/enigma2/userbouquet.plutotvcockpit_<country>.tv` |
| M3U playlist | `<Data location>/channellist.plutotvcockpit_<country>.m3u8` |
| XMLTV guide | `<Data location>/xmltv.plutotvcockpit_<country>.xml` |
| Last update time, saved watch positions | `/etc/enigma2/PlutoTVCockpit/` |
| Debug log | the Enigma2 debug log folder (`/home/root/logs` by default) |

## Troubleshooting

**The bouquet is empty or not created.**
Press **GREEN** in the plugin and wait for the progress to finish. If you get *There is no data for ...*, Pluto TV does not serve that country to your address; pick another country.

**Channels work but there is no programme guide.**
Install the **EPGImport** plugin and update the bouquet again (**GREEN**).

**A channel does not start.**
Wait a few seconds; the first zap after a restart may need to sign in to Pluto TV first. If it keeps failing, update the bouquet. If you use *JMP2*, try *Stitcher*, because that service can be down or serve empty streams.

**VoD shows no data.**
Check the internet connection and the **VoD country**. Use BLUE to try another country.

**I changed the country or mode but the channels are the old ones.**
The bouquet is only rewritten by an update. Press **GREEN**, or save the settings with a changed country (or a changed Stream source with *Stream proxy* off).

**Reporting a problem.**
Set **Log level** to *DEBUG* in the settings, reproduce the problem, and attach the Enigma2 debug log. Lines of the plugin start with `PTV:`, those of the stream proxy with `SPC:`. Set the level back afterwards.
