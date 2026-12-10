# Changelog

## [Table of Contents]
- [Unreleased](#unreleased)
- [5.1.0](#510---2026-09-14)
- [5.0.0](#500---2026-08-24)
- [4.0.0](#400---2026-04-28)
- [3.4.0](#340---2026-01-12)
- [3.3.0](#330---2025-12-23)
- [3.2.1](#321---2025-12-12)
- [3.2.0](#320---2025-11-25)
- [3.1.1](#311---2025-11-19)
- [3.1.0](#310---2025-10-28)
- [3.0.1](#301---2025-09-29)
- [3.0.0](#300---2025-09-20)
- [2.6.0](#260---2024-10-09)
- [2.5.1](#251---2024-08-13)
- [2.5.0](#250---2024-07-30)
- [2.4.0](#240---2024-07-24)
- [2.3.0](#230---2024-03-21)
- [2.2.0](#220---2024-03-15)
- [2.1.0](#210---2024-02-28)
- [2.0.0](#200---2023-12-17)
- [1.4.0](#140---2023-12-11)
- [1.3.1](#131---2023-12-08)
- [1.3.0](#130---2023-11-28)
- [1.2.1](#121---2023-11-24)
- [1.2.0](#120---2023-11-15)
- [1.1.0](#110---2023-10-05)
- [1.0.6](#106---2023-09-25)
- [1.0.5](#105---2023-09-20)
- [1.0.4](#104---2023-09-14)
- [1.0.3](#103---2023-07-29)
- [1.0.2](#102---2023-07-28)
- [1.0.1](#101---2023-06-29)
- [1.0.0](#100---2023-06-27)
- [1.0.0-beta.4](#100-beta4---2023-05-17)
- [1.0.0-beta.3](#100-beta3---2023-05-16)
- [1.0.0-beta.2](#100-beta2---2023-05-10)
- [1.0.0-beta.1](#100-beta1---2023-05-09)

## [Unreleased][]
### Added
- Analysis: added support for [foo_uie_jsplitter](https://hydrogenaudio.org/index.php/topic,126743.msg1087367.html#msg1087367) analysis, which should be compatible with any format as long as foobar2000 is able to play it, no longer requiring third party binaries. Note this mode is currently limited to a downmix of all channels.
- Installation: added support for [foo_component_update_checker](https://github.com/p2ashiura/foo_component_update_checker). Those who use that component, will get automatic notifications about package updates from now on (not nightlies).
- Installation: initial support for [foo_js_panel](https://github.com/santiagorod92/foo_js_panel) v1.17.2+. Note any errors regarding scripts on such JS-Host should be reported to component dev first.
### Changed
- Analysis: improved default File name TF format to better handle tags with '|' or non ASCII chars at end of folder names, so they match foobar2000 converter output paths. This is in fact a workaround to a [foobar2000 undesired behaviour](https://hydrogenaudio.org/index.php/topic,129623.0.html).
- UI: expanded range to control offset for the negative part of the waveform (lower) from -1 to 1.
- UI: minor improvements to some input popups requiring array of strings.
- Console: minor improvements to analysis logging.
- Readmes: greatly improved documentation with differences between all analysis modes and FAQ.
- Helpers: replaced nircmd.exe with nircmdc.exe so all recycle bin errors are directly handled by console.
- Helpers: create full folder tree on file/folder remove.
- Installation: fonts installation is no longer needed when using JSplitter. Fonts will be directly loaded on real time, without system wide installation.If any font is missing (Unix systems), install required fonts from [here](https://github.com/regorxxx/foobar2000-assets/tree/main/Fonts) either system-wide or use the user fonts feature as seen [here](https://hydrogenaudio.org/index.php/topic,130149.msg1090600.html#msg1090600).
- Installation: new user fonts feature which allows to override or load any custom font in JSplitter by adding them at '[FB2K_PROFILE]\js_data\fonts' folder. Additionally package has real time built-in support for up to 7 different popular emoji fonts (also for flags), ready to be used at any custom font field. See [here](https://hydrogenaudio.org/index.php/topic,130149.msg1090600.html#msg1090600) for more info.
- Installation: package description will now contain the build timestamp ('Package built: YYYY/MM/DD hh:mm') as first line; meant to be used on nightlies (which don't follow semVer).
- Installation: new installations will use D2D draw mode by default.
- Installation: minimum JSplitter version is now v4.4.6+ or v3.9.14+.
- Installation: minimum foobar2000 version is now v1.6.20.
### Removed
### Fixed

## [5.1.0] - 2026-09-14
### Added
### Changed
- UI: support for D2D draw mode has been changed at the properties panel to ('- Draw mode: GDI (0), D2D (1)'). After script update, it will need to be set again if desired.
### Removed
### Fixed
- UI: menu typo fixes.
- Fixed UTF-8 script files without BOM not being properly recognized on windows.

## [5.0.0] - 2026-08-24
### Added
- Analysis: added support for [foo_audio_wizard](https://github.com/The-Wizardium/Audio-Wizard) analysis, which should be compatible with any format as long as foobar2000 is able to play it, no longer requiring third party binaries.
- UI: added new setting to control panel processing when panel is not visible (true by default), so changes are immediately displayed on panel visibility switching, without delays. See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1083496.html#msg1083496).
- UI: visualizer mode is now compatible with normalized width, so it's display can be tweaked like any other mode. Is also compatible with all waveform styles, producing different effects for each of them (previously styles can only be "seen" if the analysis resolution setting was low enough or for tracks with small length).
- UI: added fallback to front art setting for Art by TF (background setting), if no file was found.
- UI: added new mask effect setting to background. See [here](https://hydrogenaudio.org/index.php/topic,112914.msg1084108.html#msg1084108).
- UI: added new img counter setting to background while using Art by TF mode. See [here](https://hydrogenaudio.org/index.php/topic,116669.msg1083339.html#msg1083339).
- UI: file/folder (by TF) modes now allow Microsoft MS-DOS wildcards at end of path. See [here](https://ss64.com/nt/syntax-wildcards.html).
- UI: new art matching file sorting for file/folder (by TF) modes: creation date, explorer order and random order.
- UI: added setting to control offset for the negative part of the waveform (lower). Previous behavior was equivalent to 0 value, but setting it to -1 will ensure top and bottom parts are aligned.
- Styles: added 'Rounded Bars (gradient)', meant to be used along the negative wave offset setting above at -1, to mimic [Namida style](https://github.com/namidaco/waveform_extractor).
- External integration: new callbacks.
	* 'Not-A-Waveform-Seekbar-SMP: switch enable panel'		-> { window: string[] }
	* 'Not-A-Waveform-Seekbar-SMP: enable panel'			-> { window: string[] }
	* 'Not-A-Waveform-Seekbar-SMP: disable panel'			-> { window: string[] }
- Configuration: added new "userAgent" (Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36) and "curlImpersonate" (curl_firefox147.bat) at global settings (globSettings.json) for arbitrary downloads using curl and/or JS-host methods.
- Helpers: added curl-impersonate.exe v1.5.6. See [here](https://github.com/lexiforest/curl-impersonate).
### Changed
- Data: changed Audiowaveform data structure, not compatible with analysis data files from previous versions. Delete old files after updating (or the script will do it automatically while playing tracks).
- Data: schema is now saved along track's waveform data, to ensure compatibility in future versions and/or other software. Any previous data file is still fully compatible (except Audiowaveform), using hardcoded schema as fallback.
- UI: improved messages related to binaries/components.
- UI: 'Open data file' menu entry now shows explorer window with such file selected (instead of just the folder).
- UI: support for dark themed popups if JS host allows it.
- UI: improved blend color mode to use a mix of CUI/DUI colors when no art is available (like Biography and Library-Tree-SMP do).
- UI: improvements on dynamic colors handling in some cases where main colors have low luminance.
- Helpers: updated curl.exe to v8.20.0-slim. See [here](https://github.com/lordmulder/cURL-build-win32).
- Helpers: updated 7za.exe to v26.01. See [here](https://www.7-zip.org/download.html).
- Helpers: code cleanup.
- Helpers: updated helpers.
### Removed
### Fixed
- UI: fixed display errors on waveform (fill) style for visualizer mode.

## [4.0.0] - 2026-04-28
### Added
- Console: added on paint profile logging setting. Can be used to compare D2D vs GDI painting performance for ex. Only enable it while needed, it will flood the console log while playing every 60 seconds! See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1078621.html#msg1078621)
- UI: new available values for normalized width, specially at low range.
- UI: added support for D2D draw mode if JS Host supports it (currently only JSplitter 3.7.8+ or 4.1.0+). It must be set per instance, at the properties panel ('Draw mode: GDI (0), D2D (1)'). If JS Host doesn't support it, it will fallback to GDI. Note D2D mode may produce UI artifacts under Wine or not be fully equivalent to GDI, use at your own consideration and only report problems to JS host component devs.
- UI: ported all background art effect settings to D2D effects. Note bloom will render in a similar way to GDI+ but mute and edge are noticeably different. There is a new setting while using D2D draw mode (see above) to force the GDI+ effect looks, in case D2D draw mode is preferred but also the previous effect looks. In the future, if the list of D2D effects is expanded, enabling that setting will make these new effects unavailable (since they will not have a GDI+ counterpart).
- UI: added multiple new background art effects and image histogram while using D2D draw mode. See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1079362.html#msg1079362).
- UI: added new art mode 'By priority' which lets you set different art types by priority order to use if one is not available for current track. The submenu will show the list of art types set and the parent menu the actual one used. This feature also allows to specify between default, stub or embedded art (contrary to the other modes). Works like 'Album art' script bundled with JSP3 panel, see [here](https://hydrogenaudio.org/index.php/topic,116509.msg1079405.html#msg1079405).
- UI: added scrolling using keyboard arrows (left|down and right|up.). Seek ahead/back steps, unit (s, ms or % of length) and reverse scrolling follow the same settings than mouse wheel.
- UI: added multiple mouse cursor effects.
### Changed
- Analysis: changed default points per second to 10.
- Installation: panel menu, accessed through 'Ctrl + Win + R. Click' (which works globally on any script and panel, at any position), now also includes the script version number and a submenu to check and set auto-updates.
- UI: improvements on dynamic colors application in some cases.
- UI: improvements on dynamic colors handling for almost B&W art or with a lightly tinted by a single color.
- UI: improvements on dynamic colors handling related to K-means++ with OKLAB color space when using JSplitter v3.7.10+ or v4.1.0+ as JS host. See [here](https://hydrogenaudio.org/index.php/topic,126743.msg1078415.html#msg1078415).
- Helpers: support for long paths (>260 chars) in multiple internal file handling functions.
- Readmes: readmes submenus are now renamed to 'Help' in all instances.
### Removed
### Fixed
- UI: small fixes for background blend color mode.
- UI: fixed art cycling glitch on background folder mode after using the mouse wheel.
- UI: fixed repainting glitches while seeking with mouse wheel.

## [3.4.0] - 2026-01-12
### Added
- Styles: added 'Process bar' similar to a loading bar without any waveform-amplitude data.
- Styles: added 'Process bar (filled)' similar to 'Process bar' but with filled interior.
- Styles: added 'Process bar (gradient)' similar to 'Process bar (filled)' but with filled interior. Colors are applied as a gradient instead of using hard transitions.
- Styles: added 'Process bar (gradient-scaled)' similar to 'Process bar (gradient)' but colors are shifted according to waveform amplitude.
- UI: added new setting to control colors shift on styles using gradients, from 0 (reversed) to 1 (standard). 0.5 may be used to display symmetric gradients (centered).
- UI: added background y-axis margin setting. It only applies when cropping is set to none. While using any other mode, it stretches the image instead. This setting can be directly changed using the mouse wheel + CTRL + ALT + SHIFT too. Note in all my scripts UI elements can be resized using the mouse wheel + CTRL + ALT. And background settings are always accessed also pressing SHIFT.
- UI: added background art mode cycling when using the mouse wheel + SHIFT. It will only cycle between art actually present for current track, omitting not found ones.
- UI: added new background setting for art crop: center (default), bottom, top.
- UI: added new background setting for art zoom, similar to the effect at Library-Tree-SMP (in that case is based on blur level).
- UI: added new background art mode 'Folder' which allows to display any image from a given folder path, like 'thumbs.js' SMP/JSplitter sample. Along this mode, added new cycle settings and file sorting (by name or date) to control how images are chosen. Images within folder can be cycled using the mouse wheel + SHIFT too. Note background settings are always accessed pressing SHIFT.
- UI: added new background setting to prefer placement of dark colors at the outer edge of the panel in bigradient color mode.
- UI: added new background setting for art reflection effects. Only available when crop setting is set to none.
- UI: added new background settings for basic art manipulation.
- UI: added blend color mode which mimics [Library-Tree-SMP](https://github.com/regorxxx/Library-Tree-SMP/), Biography blend theme. Requires art enabled.
- UI: added DUI/CUI color settings for background, which are applied on the color mode used.
### Changed
- UI: all settings mentioning transparency have been changed to opacity, some properties will be lost on update as result.
- UI: cleanup and rework of background submenu and its integration with other settings.
- UI: 'Folder' and 'Path' art modes on background now support TF expressions.
- UI: improvements on dynamic colors handling related to background color identification (mixing the art, color settings, etc.).
- UI: current time indicator now uses the built-in effect for the given style for ffprobe too, unless the point width is too small (taking into consideration normalized width settings). This condition now applies to any binary mode used.
- Dependencies: internal changes to how binaries are handled.
- Code cleanup and performance improvements if panel is disabled or during startup.
- Code cleanup and performance improvements for background code. In particular when art has been set to be invisible for exclusive art colors processing or set to none.
### Removed
### Fixed
- UI: repaint glitches in some cases when original number of frames (before normalization) was too low, usually for <1 min tracks.

## [3.3.0] - 2025-12-23
### Added
- Styles: added 'SoundCloud' similar to 'Bars (filled), with half-width reflection at bottom, and special transparency and bar size effects. See [here](https://hydrogenaudio.org/index.php/topic,124385.msg1074302.html#msg1074302).
- Styles: added 'SoundCloud (gradient)' similar to 'Bars (filled), with half-width reflection at bottom, and special transparency and bar size effects. Colors are applied as a gradient instead of using hard transitions. See [here](https://hydrogenaudio.org/index.php/topic,124385.msg1074304.html#msg1074304).
- Styles: added 'Waveform (filled)' similar to 'Waveform' but with filled interior using polygons. See [here](https://hydrogenaudio.org/index.php/topic,124385.msg1074279.html#msg1074279).
- Styles: added 'Bars (filled)' similar to 'Bars' but with filled interior. See [here](https://hydrogenaudio.org/index.php/topic,124385.new.html#info_1074549).
- Styles: added 'Bars (gradient)' similar to 'Bars (filled)'. Colors are applied as a gradient instead of using hard transitions. See [here](https://hydrogenaudio.org/index.php/topic,124385.new.html#info_1074549).
- Styles: added 'Tree' similar to a Christmas tree on X-axis. Note it's appearance is heavily influenced by resolution, i.e. point width (and the 'Normalize Width' setting). See [here](https://hydrogenaudio.org/index.php/topic,124385.msg1074279.html#msg1074279).
- Styles: added 'Half-Bars (filled)' similar to 'Half-bars' but with filled interior. See [here](https://hydrogenaudio.org/index.php/topic,124385.new.html#info_1074549).
- Styles: added 'Half-Bars (gradient)' similar to 'Half-bars (filled)'. Colors are applied as a gradient instead of using hard transitions. See [here](https://hydrogenaudio.org/index.php/topic,124385.new.html#info_1074549).
- Colors: added 'SoundCloud' colors preset.
- UI: added new setting to only show the tooltip while seeking (i.e. L. Clicking over the panel).
- UI: added new setting to tweak whether extended info is shown at tooltip or not.
- UI: added new setting to background to skip following selection if follow now playing is active.
- UI: added new setting to background when using art to apply a special circular blur effect instead of an homogeneous blur.
- UI: new color presets for waveform and background.
### Changed
- UI: changed default background settings for a more cohesive experience along [Library-Tree-SMP](https://github.com/regorxxx/Library-Tree-SMP/), Biography and dark mode.
- UI: improvements on dynamic colors handling in some extreme cases with main and secondary colors being almost equal.
- UI: improvements to dynamic colors handling for background and server-color sources. Added warning when trying to activate both at the same time.
- Styles: added safeguards against manual editing of the waveform styles at the properties panel, with fallback to default style if it's not recognized.
- Dependencies: 'Mode' submenu will now indicate whether the binary used is the one bundled with the script or external (binaries folder).
- Dependencies: new menu entry at 'Mode' submenu to open the binaries folder.
- Dependencies: if 'Binaries\audiowaveform' folder exists, script will now copy built-in audiowaveform dependencies to it -if they are missing- and prefer such path. Otherwise, it will directly use the binary bundled along the package. This way, if you put your own binaries they are always preferred on first init but simplifies usage for any other case.
- Update audiowaveform binaries to 1.11.0.
### Removed
### Fixed
- Dependencies: audiowaveform binary not being copied to required dir on first init.
- UI: fixed glitches in rare cases related to unplayed/played times recognition.
- UI: fixed internal transparency table producing glitches on some settings.
- UI: fixed repainting glitches in case seeking was done with a third party panel.
- UI: fixed tooltip not being deactivated immediately (but on next restart) when changing the 'Show tooltip' setting.
- Analysis: fixed audiowaveform analysis failure on filenames with non-latin chars. Not an script issue, but a limitation of previous binaries. See [Issue 6](https://github.com/regorxxx/Not-A-Waveform-Seekbar-SMP/issues/6).

## [3.2.1] - 2025-12-12
### Added
### Changed
### Removed
### Fixed
- JSplitter: fixed compatibility bug with JSplitter (any version) due to improper constructor used on JS Host as reported [here](https://github.com/regorxxx/Infinity-Tools-SMP/pull/6) and [here](https://hydrogenaudio.org/index.php/topic,126743.msg1073615.html#msg1073615).

## [3.2.0] - 2025-11-25
### Added
- UI: UI elements are now resizable using Alt + Ctrl + Mouse wheel. Currently it applies to waveform points' size, using 'normalized width' setting.
### Changed
### Removed
### Fixed

## [3.1.1] - 2025-11-19
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed
- Analysis: changed default TF path pattern for analysis files to better handle non Latin chars.

## [3.1.0] - 2025-10-28
### Added
- UI: new setting to enable/disable tooltip.
### Changed
- Configuration: global support for %fb2k_component_path%, %fb2k_profile_path% and %fb2k_path% in any input asking for paths.
- Configuration: improved handling of user definition files found at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\' in case they got corrupted. The corrupted file will be backed up at the same folder and a new one created. Popups will warn about it, no longer requiring user actions. See [here](https://hydrogenaudio.org/index.php/topic,120978.msg1071225.html#msg1071225).
- Analysis: default TF path pattern for analysis files changed to use abbreviations for album and title, which enhances compatibility on systems which can't properly handle +256 characters in paths.
- Export settings: now uses '[FOOBAR PROFILE FOLDER]\js_data\export' folder at exporting.
- UI: smoother animations with softer jumps between steps.
- UI: smoother transitions when pausing/playing using animations.
- UI: animation support to all style modes (previously only working on 'waveform').
- UI: smoother tooltip when moving mouse over panel.
- UI: tooltip now shows current playback position under mouse for seeking purposes.
- UI: dynamic colors are not applied until a new file (on track change) is scanned and displayed.
- UI: multiple minor fixes using and enhancements 'On demand' track mode.
### Removed
### Fixed
- UI: waveform not updating when switching animation setting.
- UI: fix animation when displayed waveform doesn't match the current track on 'On demand' track mode.
- UI: multiple minor fixes and enhancements using 'On demand' track mode.
- UI: multiple minor fixes and enhancements using 'Visualizer' binary mode.
- Fix crash using 'On demand' track mode while playing a track.
- Fix crash on new installations due to missing variable.

## [3.0.1] - 2025-09-29
### Added
### Changed
- UI: color extraction from background art is now done before blur is applied. Done after blur returned gray tones in so many unintended cases.
### Removed
- Installation: fonts are no longer bundled at '_resources' folder, but found at: https://github.com/regorxxx/foobar2000-assets/tree/main/Fonts
### Fixed
- UI: fixed some cases where first point showed a false huge amplitude difference, compared to the rest of the waveform, when using normalize width feature.
- Auto-update: fix error including a file when enabling auto-updates if it was previously disabled.

## [3.0.0] - 2025-09-20
### Added
- Track: added settings for the track displayed, no longer limited to the playing track. Allows to set playing track, selected track and blank as options which can be sorted by priority.
- Track: added an additional option to only render tracks on-demand. In this mode, a new menu entry appears which must be clicked to render the waveform for the selected tack. This waveform will be statically displayed even if selecting changes or other tacks are played (animations and time update will be disabled in such cases). Seeking will play the original source track.
- Multi-channel: added multi-channel support. Requires tracks to be re-analyzed with the setting enabled. Channels are displayed vertically stacked and independent channels may be shown/hidden at the settings. Additionally, there is a down-mixing setting to mix the desired channels into a single one (contrary to single-channel mode, it's only applied to the displayed channels). Note multi-panel support allows to show now one channel per panel too with these new settings.
- Styles: added 'VU Meter' style which mimics other VU Meter components based on bars/gradients. Note accuracy may depend on the mode and analysis setting (resolution, RMS, peak, etc.). It also has multi-channel support (see above).
- Installation: new panel menu, accessed through 'Ctrl + Win + R. Click' (which works globally on any script and panel, at any position), used to export/import panel settings and any other associated data. These entries may be used to fully backup the panel data, help when moving between different JS components (JSplitter <-> SMP) or even foobar2000 installations, without needing to manually backup the panel properties or other external files (like .json, track's analysis data, etc.).
- UI: new menu entry to share current UI settings across all available Seekbar panels within foobar2000. It can be found at the settings menu 'UI' submenu (and also at the panel menu, see above). Every other panel will be highlighted and show a popup asking to import or ignore the new settings.
- UI: added linear and logarithmic scaling settings.
- UI: added dynamic colors support based on track's artwork. It follows the background cover mode settings and must be enabled on 'colors' submenu.
- UI: added scrolling using the mouse wheel (horizontal or vertical). Seek ahead/back steps, unit (s, ms or % of length) and reverse scrolling may be tweaked at the settings (see 'Other settings').
- UI: exposed background gradient focus setting, i.e. where the center color will be at its highest intensity.
- UI: added tooltip to panel adjusted to be shown only after 1.5 seconds and disappear again after that time so it doesn't annoy during seeking.
- UI: exposed color settings via window.NotifyOthers() method for themes/multi-panel support. You may pass a color scheme -size 6 recommended- (output from GetColourScheme()) at 'Colors: set color scheme' (applies to all compatible panels) or 'Seekbar: set color scheme' (applies only to this script), which will set appropriate colors following panel's color logic; alternatively you may set direct color settings at 'Seekbar: set colors' which needs an array of 6 colors or an object {background, main, alt, currPos, mainFuture, altFuture}. Panel has also independent settings to listen to colors from other panels or sending colors (as a color-server) to others. Additionally, local color processing from art may be disabled (in case colors are meant to be set only by server). See [this](https://github.com/regorxxx/Not-A-Waveform-Seekbar-SMP/issues/4) and [this](https://hydrogenaudio.org/index.php/topic,120980.msg1069107.html#msg1069107).
- Storage: added 3 storage modes to control if data files are saved for any track, only tracks from library or nothing.
- Readme: readme is shown as popup on first installation and available at the settings menu.
- Console: added selective console logging settings.
### Changed
- Installation: added popup warnings when scripts are installed outside foobar2000 profile folder. These checks can be tweaked at globSettings.json.
- Installation: script may now be installed at any path within the foobar profile folder, no longer limited to '[FOOBAR PROFILE FOLDER]\scripts\SMP\xxx-scripts\' folder. Obviously it may still be installed at such place, which may be preferred if updating an older version.
- Installation: multiple improvements to path handling for portable and non-portable installations. By default scripts will always try to use only relative paths to the profile folder, so scripts will work without any change when exporting the profile to any other installation. This change obviously doesn't apply to already existing installations unless restoring defaults.
- Analysis: exposed resolution setting (previously fixed to a hardcoded value) and unified it across all binary modes. Now both FFprobe (frames/samplerate) and Audiowaveform (px/second) calculate the same amount of data at a given resolution adjusting the setting to the track's samplerate. Resolution is now set in points [of data] per second (every point has 2 values, i.e. + and -), with a default value of 2. This is independent to display settings, so it affects how many data points are available for painting (which can be changed later) but also the data file size (higher resolution, bigger sizes). Note changing the setting will not force re-analysis of previously played tracks; delete previous analysis data files in case you want to apply it.
- Analysis: default TF path pattern for analysis files changed to better handle track with multiple artists, slashes, Cyrillic and special chars and some errors with unwanted spaces. Restore defaults by leaving it empty at the input popup for the setting.
- UI: animations are now also allowed on full mode (entire waveform). On partial mode it only animates the unplayed part.
- UI: adjusted default transparency values on new installations.
- UI: unified script updates settings across all my scripts, look for 'Updates' submenu.
- UI: changed FFprobe default display mode to linear scaling (like Audiowaveform).
- UI: renamed some settings to better show which ones affect the 'unplayed' section. They should be more familiar now to people using [foo_wave_minibar_mod](https://www.foobar2000.org/components/view/foo_wave_minibar_mod) component.
- UI: dead items now show a 'Dead or not found item.' message instead of non compatible or being stuck on analyzing. URLs still show the non compatible format.
- UI: workaround for DPI checking under multiple OSes, specially for Wine (Unix).
- UI: better color adjustment of current position when using dynamic colors to ensure high enough contrast against background.
- Readme: added FAQ section.
- Helpers: updated helpers.
- Helpers: general code cleanup on menus internal code. Please report any bug on extra separators or menu entries not working as expected.
- Update audiowaveform binaries to 1.10.1.
### Removed
### Fixed
- UI: missing transparency setting for current position.
- UI: '&' being displayed as '_' on tooltips.
- UI: wrong position on second background gradient using bigradient mode.
- UI: long time bug in some cases where the current position was not properly painted (in width).
- UI: repaint glitch after pausing due to foobar playback time delayed callback.
- UI: show compatible extensions doesn't show the incompatible file tip if there is no selection available.
- UI: width margins not being adjusted on size change.
- Fixed some cases where stopping playback during analysis or changing the playing track affected shown data. Now files are analyzed (and saved) on the background, independently of what the panel shows (which depends on actual playback).
- Workaround for foobar2000 bug, the reported playback time was a non-safe value and could lead to crashes. See [here](https://hydrogenaud.io/index.php/topic,127620.msg1061036).
- Fixed some misspelled terms on UI and variables (which also lead to some minor bugs).

## [2.6.0] - 2024-10-09
### Added
- Analysis: expanded the list of compatible files with FFprobe. Thanks @TT-ReBORN.
- UI: new menu entry which shows if the currently playing (or focused) item is incompatible with the binary mode chosen and also shows a popup with the list of extensions supported.
### Changed
- Analysis: default TF path pattern for analysis files now removes/replaces any non ASCII value on new installations.
- [JSplitter (SMP)](https://foobar2000.ru/forum/viewtopic.php?t=6378&start=360) support and ES2021 compatibility.
- Helpers: in case saving a file throws an error due to long paths (+255 chars) a warning popup will be shown.
- Helpers: updated helpers.
### Removed
### Fixed
- UI: compressed files don't display neither an "incompatible format" nor the visualizer as fallback.
- UI: 'Visualizer during analysis' setting was overriding the 'Visualizer for incompatible files' in some cases, displaying the visualizer indefinitely for incompatible files (and not just during the analysis).

## [2.5.1] - 2024-08-13
### Added
### Changed
- Helpers: updated helpers
### Removed
### Fixed

## [2.5.0] - 2024-07-30
### Added
### Changed
- UI: minimum size of data points is now set to 1px (for any style) instead of 0.5px to be on the safer side when implemented on slow systems or other SMP themes.
- UI: cleanup of submenu names.
- Helpers: updated helpers.
### Removed
### Fixed
- UI: duplicated background submenu.
- UI: refresh rate submenu not showing the actual setting used (with a check).

## [2.4.0] - 2024-07-24
### Added
- UI: added album art caching for panel background whenever selecting/playing track changes but belongs to the same album. It checks for same album name and parent directory. 
- Configuration: expanded user configurable file at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json' with a new setting for console logging to file. Disabled by default. Now this is a change from the previous behavior, where console was always logged to 'console.log' file at the [FOOBAR PROFILE FOLDER]. It can now be switched, but since it's probably not useful for most users is disabled by default.
### Changed
- Helpers: updated helpers.
### Removed
### Fixed
- Configuration: .json files at 'foobar2000\js_data\presets\global' not being saved with the calculated properties based on user values from other files.
## [2.3.0] - 2024-03-21
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [2.2.0] - 2024-03-15
### Added
- Configuration: expanded user configurable file at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json' with a new setting for panel repaint debugging purpose. Disabled by default.
- Configuration: expanded user configurable file at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json' with a new setting to check OS features on every panel startup. Enabled by default. This has been the default behavior since OS' features check was implemented, but it can now be disabled to improve init performance a bit, specially at foobar2000 startup (since it seems to hang in some cases when running it on slow HDDs or systems).
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [2.1.0] - 2024-02-28
### Added
- Configuration: added integrity checks to global user settings files, found at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\[...].json'. In particular queries are now check to ensure they are valid and will throw a popup at init otherwise. Other settings are check to ensure they contain valid values too.
- Configuration: expanded user configurable file at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json' with a new setting to output to console profiling logs at script init. They work globally. Disabled by default.
### Changed
- Helpers: updated helpers.
- Console: improved log file formatting on windows text editors which parse new lines only with CR+LF instead of LF.
- Update audiowaveform binaries to 1.9.1.
- Code cleanup.
### Removed
### Fixed
- Minor fixes.

## [2.0.0] - 2023-12-17
### Added
- UI: color settings for the current position indicator.
- UI: transparency settings for all UI elements.
- UI: new implementation of background settings, equal to the one found at [Timeline-SMP](https://github.com/regorxxx/Timeline-SMP), which allows to use covers, colors, gradients, etc. This is in addition to the background for the waveform, which is painted on top (so they can be mixed).
### Changed
- UI: changed defaults settings on new installations for a more modern look.
- UI: on partial mode, the background after current position is now displayed too (without needing to use 'paint after current'). To hide it (previous behavior) set color to none or transparency to 0
- UI: optimized repainting to use less resources.
- UI: performance improvements when some elements are disabled due to color set to none or transparency set to 0.
### Removed
### Fixed
- UI: 'Enable animation' menu entry is now grayed out on visualizer mode, since it's always active by design. It will also show a check in such case no matter the settings saved (at other modes).

## [1.4.0] - 2023-12-11
### Added
- UI: added settings to tweak the desired refresh rate.
- UI: added entries to set custom colors at the color presets menu.
### Changed
- UI: improved color presets menu.
### Removed
### Fixed
- UI: long time bug in some cases where the current position was not properly painted (in width).

## [1.3.1] - 2023-12-08
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [1.3.0] - 2023-11-28
### Added
- UI: added setting to disable tooltip on all scripts. Found at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json', by changing 'bTooltip'. By default tooltip is always shown. This setting will never be exposed within foobar, only at this file.
### Changed
- Helpers: updated helpers.
- Improved error messages about features not working related to OS checks (at startup) with tips and warnings.
### Removed
### Fixed

## [1.2.1] - 2023-11-24
### Added
### Changed
- Console: reduced max log file size to 1 MB.
- Helpers: updated helpers.
### Removed
### Fixed

## [1.2.0] - 2023-11-15
### Added
- Auto-update: added -optional- automatic checks for updates on script load; enabled by default. Compares version of current file against GitHub repository. Manual checking can also be found at the settings menu. Setting may also be globally switched at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json', by changing 'bAutoUpdateCheck'. It will apply by default to any new installed script (previous scripts will still need to be manually configured to change them).
- Added setting to disable popups related to features not being supported by the OS (at startup). Found at '[FOOBAR PROFILE FOLDER]\js_data\presets\global\globSettings.json', by changing 'bPopupOnCheckSOFeatures'. By default popups are always shown. This setting will never be exposed within foobar, only at this file.
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [1.1.0] - 2023-10-05
### Added
### Changed
- Configuration: expanded user configurable files at '[FOOBAR PROFILE FOLDER]\js_data\presets\global' with new queries. File will be automatically updated with new values (maintaining the user settings).
- Configuration: improved the user configurable files update check for missing keys.
- Helpers: updated helpers.
### Removed
### Fixed

## [1.0.6] - 2023-09-25
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [1.0.5] - 2023-09-20
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [1.0.4] - 2023-09-14
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [1.0.3] - 2023-07-29
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed

## [1.0.2] - 2023-07-28
### Added
### Changed
- Helpers: updated helpers.
### Removed
### Fixed
- Fix for non [standard hyphen chars](https://jakubmarian.com/hyphen-minus-en-dash-and-em-dash-difference-and-usage-in-english/) on path names.

## [1.0.1] - 2023-06-29
### Added
### Changed
### Removed
### Fixed
- Helpers: fixed incorrect warning about missing font.

## [1.0.0] - 2023-06-27
### Added
- UI: new option to normalize waveform points width, independent of the track length, instead of having smaller points for longer tracks and bigger points for shorter ones. Desired width is configurable (it may not exactly adjust to it, and should be taken as an approx. value).
### Changed
- UI: half-bars style did not paint negative points (omitted them instead of painting them inverted). It looked fine on previous usage cases (since bars were too small), but with the new 'normalize width' option there were cases with visible blank spaces. A new option has been added to revert back to the old behavior with negative values being omitted, which may look better in some settings (only available for half-bars style).
- UI: optimized painting -without normalization enabled- with really long tracks (> 10 min). In case points would overlap, they are now skipped. This avoids painting too many points when fewer would render the same waveform, thus reducing the CPU usage.
- Analysis: new tracks are only analyzed/displayed 1 sec after playback starts (to avoid excessive CPU usage when previewing/skipping a lot of consecutive tracks). Other scripts should use newTrackQueue() instead of newTrack() to use this feature.
- Analysis: improved exotic filename parsing for FFprobe. Thanks @TT-ReBORN.
### Removed
### Fixed
- Analysis: enhanced data validation in some corner cases, for ex. previewing/skipping a lot of consecutive tracks (which made the panel crash at some point due to corrupted data). Now this data is also discarded. This is in addition to the other changes to avoid this situation.

## [1.0.0-beta.4] - 2023-05-18
### Added
- Animation: added new option to completely disable animation on 'partial' mode.
### Changed
- Menu: reworked and simplified menu options (similar to Georgia-ReBORN).
### Removed
### Fixed

## [1.0.0-beta.3] - 2023-05-16
### Added
### Changed
- Portable: expanded binaries path verification to standard script installation.
### Removed
### Fixed
- Animation: panel is not repainted (and thus animated) while track is paused.

## [1.0.0-beta.2] - 2023-05-10
### Added
### Changed
### Removed
### Fixed
- UI: top margin not being respect in some cases.
- Menu: check for 'Enable seekbar' menu entry not working.
- Data: data verification failing on Audiowaveform mode.

## [1.0.0-beta.1] - 2023-05-09
### Added
- First beta release.
### Changed
### Removed
### Fixed


[Unreleased]: ../../compare/v5.1.0...HEAD
[5.1.0]: ../../compare/v5.0.0...v5.1.0
[5.0.0]: ../../compare/v4.0.0...v5.0.0
[4.0.0]: ../../compare/v3.4.0...v4.0.0
[3.4.0]: ../../compare/v3.3.0...v3.4.0
[3.3.0]: ../../compare/v3.2.1...v3.3.0
[3.2.1]: ../../compare/v3.2.0...v3.2.1
[3.2.0]: ../../compare/v3.1.1...v3.2.0
[3.1.1]: ../../compare/v3.1.0...v3.1.1
[3.1.0]: ../../compare/v3.0.1...v3.1.0
[3.0.1]: ../../compare/v3.0.0...v3.0.1
[3.0.0]: ../../compare/v2.6.0...v3.0.0
[2.6.0]: ../../compare/v2.5.1...v2.6.0
[2.5.1]: ../../compare/v2.5.0...v2.5.1
[2.5.0]: ../../compare/v2.4.0...v2.5.0
[2.4.0]: ../../compare/v2.3.0...v2.4.0
[2.3.0]: ../../compare/v2.2.0...v2.3.0
[2.2.0]: ../../compare/v2.1.0...v2.2.0
[2.1.0]: ../../compare/v2.0.0...v2.1.0
[2.0.0]: ../../compare/v1.4.01...v2.0.0
[1.4.0]: ../../compare/v1.3.1...v1.4.0
[1.3.1]: ../../compare/v1.3.0...v1.3.1
[1.3.0]: ../../compare/v1.2.1...v1.3.0
[1.2.1]: ../../compare/v1.2.0...v1.2.1
[1.2.0]: ../../compare/v1.1.0...v1.2.0
[1.1.0]: ../../compare/v1.0.6...v1.1.0
[1.0.6]: ../../compare/v1.0.5...v1.0.6
[1.0.5]: ../../compare/v1.0.4...v1.0.5
[1.0.4]: ../../compare/v1.0.3...v1.0.4
[1.0.3]: ../../compare/v1.0.2...v1.0.3
[1.0.2]: ../../compare/v1.0.1...v1.0.2
[1.0.1]: ../../compare/v1.0.0...v1.0.1
[1.0.0]: ../../compare/v1.0.0-beta.4...v1.0.0
[1.0.0-beta.4]: ../../compare/v1.0.0-beta.3...v1.0.0-beta.4
[1.0.0-beta.3]: ../../compare/v1.0.0-beta.2...v1.0.0-beta.3
[1.0.0-beta.2]: ../../compare/v1.0.0-beta.1...v1.0.0-beta.2
[1.0.0-beta.1]: ../../compare/5ae07355...v1.0.0-beta.1
[1.0.0-beta.1]: ../../compare/5ae07355...v1.0.0-beta.1