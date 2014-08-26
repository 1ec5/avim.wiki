**English** | [Español](Historia de las versiones) | [Tiếng Việt](Lịch sử phiên bản)

Notes about versioning:
* Until version 20061001, the version number indicated the extension’s release date.
* Starting with the 20080224._x_ series, the first part indicated the version of avim.js that the extension was based on, while the remaining version part indicated the version of the extension itself, expressed as a Subversion revision number.
* Starting with version 20080728.524, the second version part no longer indicates a Subversion revision number, now that AVIM has moved to a Git repository.

### Version 20080728.525 (in development)

* Reduced memory usage when multiple windows are open.
* Fixed typing regressions.
* Added support for Silverlight in Firefox 32 and above.
* AVIM now recognizes Silverlight applets after dismissing [click-to-play](https://blog.mozilla.org/futurereleases/2013/09/24/plugin-activation-in-firefox/).
* In rich text editors, as well as in Komodo IDE and Komodo Edit, the caret now stays in the right place after undoing and redoing.
* AVIM once again detects when Mudim is on while about:addons is open.

### Beta version <a href="http://avim.1ec5.org/downloads/avim-20080728.525b.xpi" type="application/x-xpinstall" rel="bookmark">20080728.525b</a> (Monday, August 18<sup>th</sup>, 2014)

* Improved compatibility with Firefox 34.
* Restored rudimentary support for Google Docs and Google Slides. Google’s built-in input tools feature is automatically disabled when AVIM is enabled, to avoid conflicts between the two IMEs.
* Restored support for iCloud.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.524.xpi" type="application/x-xpinstall" rel="bookmark">20080728.524</a> (Wednesday, February 26<sup>th</sup>, 2014)

* Added a Vietnamese Input menu under the Firefox menu (Windows and Linux).
* Consolidated the various toolbar buttons into a single toolbar button that resembles the status bar panel. When upgrading to Firefox 29, this button is automatically added to the toolbar.
* You can now toggle AVIM by pressing Ctrl twice in a row (⌃⌃ on the Mac), just like in AVIM for Chrome. AVIM plays a faint sound to alert you that it has been toggled. To adjust the volume, go to AVIM’s entry in about:addons and click the Options or Preferences button.
* Firefox Sync can now keep AVIM preferences synchronized across different installations of Firefox and Firefox Mobile.
* Fixed an issue in rich text controls where selecting text and pressing Backspace would delete one character too many.
* Added a Brazilian Portuguese localization by Mauro José da Silva.
* Added a Simplified Chinese localization by Wang.H.K.
* Added support for [iCloud](http://www.icloud.com/).
* Added support for Komodo Edit 8._x_.
* Added support for Silverlight 4 and above.
* Added support for [Ymacs](http://www.ymacs.org/), an emacs-style code editor.
* Added support for multiple selection in Ace.
* Removed support for 280 Slides, which has gone offline.
* The Script Monitor can now disable the Virtual Keyboard features at Google Tiếng Việt and Google Việt Nam.
* Fixed an issue in the Ace editor that in some cases caused the current line to be executed as unprivileged JavaScript code.
* Adopted the Silvermel version of the AVIM logo as the extension icon.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.450.xpi" type="application/x-xpinstall" rel="bookmark">20080728.450</a> (Saturday, March 5<sup>th</sup>, 2011)

* Restored support for Firefox 2 after over two years. (Welcome back, Windows 98 users!) Older versions of other Mozilla-based applications are now supported too.
* Added support for Firefox 4.
* Renamed the &ldquo;Auto&rdquo; input method to &ldquo;Mixed&rdquo;.
* Overhauled the preferences dialog. The reorganized and rewritten dialog is easier to understand and much more reliable. It also includes script monitor options that before were only accessible through about:config.
* Added a Dutch localization by John Willemse.
* Removed the French and Chinese localizations, which have not been maintained. If you are interested in bringing these localizations back, please contact Minh.
* Improved the security of the script monitor and Silverlight support.
* Added support for the <acronym title="HyperText Markup Language " class="initialism">HTML</acronym>5 search box, <acronym title="uniform resource locator" class="initialism">URL</acronym>, and e-mail address controls.
* Shift+Backspace (<span title="Shift">&#x21e7;</span><span title="Delete">&#x232b;</span> on the Mac) now removes a diacritical mark from the preceding word like <a href="http://k-n.co.cc/gotv/" rel="bookmark" title="Trần Kỳ Nam&rsquo;s homepage: Chương trình Gõ Tiếng Việt">GoTiengVietFx</a> does.
* Added support for multiline selection in Komodo <acronym title="Integrated Development Environment" class="intialism">IDE</acronym> and Komodo Edit.
* Added support for <a href="http://ace.ajax.org/" rel="boomkark"><acronym title="Ajax.org Code Editor">Ace</acronym></a>, the successor to Bespin.
* Added support for <a href="http://280slides.com/" rel="bookmark">280 Slides</a>.
* Moved the <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> compatibility warning from <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>&rsquo;s preferences dialog to the main Add-ons window. (The compatibility warning is not available in Firefox 4.)
* Added a help button to the preferences dialog that opens <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> help documentation in a new window.
* The script monitor can now disable <a href="http://www.google.com/webelements/virtualkeyboard/" rel="bookmark" title="Google Web Elements: Virtual Keyboard Element">Google Virtual Keyboard</a> in webpages.
* Added a button to Fennec&rsquo;s right toolbar for enabling and disabling <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.
* Fixed the input method menu in the options panel in Fennec.
* Added an option to recognize password boxes to the options panel in Fennec.
* Fixed a regression in SeaMonkey where icons would not appear for the toolbar buttons except in the Customize dialog.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.366.xpi" type="application/x-xpinstall" rel="bookmark">20080728.366</a> (Sunday, March 7<sup>th</sup>, 2010)

* Added experimental support for Microsoft Silverlight 2 and above. <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> now works in standard Silverlight textboxes. However, applets written with managed code are not supported.
* Added a German localization by <span lang="de-de" xml:lang="de-de">Erwin D. Glockner</span>.
* When `dd` (or `d9` for <acronym>VNI</acronym>) is entered immediately after a number, the `dd` now turns into the dong sign.
* Improved word boundary detection. Even with the Enforce Spelling option enabled, Vietnamese words can be typed immediately after any punctuation, as well as next to words in Chinese and other languages that do not use spaces. In particular, backslashes are now treated as word boundaries.
* Added a new finger-friendly preferences panel for Fennec 1.0.
* Fixed an issue where opening the options pane would clear the ignored <acronym title="identifier" class="initialism">ID</acronym>s list.
* Fixed an issue where a backslash was not treated as a word boundary.
* Added support for placing a combining tilde over the letter G in &ldquo;<span lang="vi" xml:lang="vi">Ng&#x0303;</span>&rdquo;, for abbreviating &ldquo;<span lang="vi" xml:lang="vi">Nguyễn</span>&rdquo;.
* <acronym title="VIetnamese Quoted-Readable">VIQR</acronym> and <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>* dead keys can now be escaped using a backslash when the Auto input method is active.
* The script monitor can now disable avim.js when typing in Wikipedia&rsquo;s experimental &ldquo;<a href="http://usability.wikimedia.org/wiki/Releases/Babaco" rel="bookmark" title="Wikipedia Usability Initiative: Releases/Babaco">Babaco</a>&rdquo; editor, as well as <a href="http://www.codeproject.com/KB/scripting/VietUni2.aspx" rel="bookmark" title="CodeProject: Fastest &amp; Smallest Vietnamese JavaScript Input Editor">VietUni 1.7</a>.
* Added support for alpha versions of Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> and Komodo Edit 6.0.
* The <a href="http://www.silvermel.net/" rel="bookmark" title="themes for firefox and thunderbird">Charamel and Silvermel</a> themes now use a creamier version of <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>&rsquo;s logo in the Add-ons window and <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>&rsquo;s options pane.
* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>&rsquo;s logo is now displayed in the Add-ons window even when the extension is disabled.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.334.xpi" type="application/x-xpinstall" rel="bookmark">20080728.334</a> (Sunday, July 5<sup>th</sup>, 2009)

* Added support for <a href="https://bespin.mozilla.com/" rel="bookmark" title="Bespin, Code in the Cloud">Bespin</a> 0.2.1 (&ldquo;Cheeky Cirrus&rdquo;) and above, including non-Mozilla installations.
* Added support for Songbird 1.2.
* &ldquo;<span lang="vi" xml:lang="vi">Đaư</span>&rdquo; is now treated as a misspelled word.
* Fixed an issue where ```gin` ``` would not become &ldquo;<span lang="vi" xml:lang="vi">gìn</span>&rdquo;.
* Fixed an issue in Windows and Linux where options in the options pane were not enabled and disabled correctly.
* Fixed an issue where the Restore to Default button was always enabled, even when the ignored <acronym title="identifier">ID</acronym>s list was already set to the default.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.325.xpi" type="application/x-xpinstall" rel="bookmark">20080728.325</a> (Friday, April 17<sup>th</sup>, 2009)

* Added experimental support for the <a href="https://bespin.mozilla.com/" rel="bookmark" title="Bespin, Code in the Cloud">Bespin</a> editor by Mozilla Labs.
* Added support for Songbird 1.1.
* Fixed an issue in Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> and Komodo Edit where <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> would not recognize SciMoz&rsquo;s wrapper frame, which is often focused instead of SciMoz itself.
* Fixed an issue where the caret would sometimes drift when redoing.
* Adjusted the Vietnamese localization&rsquo;s messages to be consistent with Firefox and Thunderbird.
* Web developers can now disable <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> within a specific textbox by setting its <a href="https://developer.mozilla.org/En/CSS/Ime-mode" rel="bookmark" title="Mozilla Developer Center: ime-mode"><code>ime-mode</code></a> <acronym title="Cascading Style Sheets" class="initialism">CSS</acronym> property to <code>disabled</code>.
* Fixed an issue in SeaMonkey where <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>&rsquo;s toolbar buttons would appear without any icons.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.306.xpi" type="application/x-xpinstall" rel="bookmark">20080728.306</a> (Saturday, February 14<sup>th</sup>, 2009)

* Eliminated lag when adding diacritics. Editing a textbox with a large amount of text no longer incurs any noticeable delay.
* Added support for the SciMoz plugin (<a href="http://www.scintilla.org/" rel="bookmark" title="Scintilla and SciTE">Scintilla</a>) in Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> and Komodo Edit.
* Fixed an issue where the entire contents of the textbox were selected after undoing; the caret now stays in place.
* Fixed automatic shifting forward of diacritics (for example, &ldquo;tóan&rdquo; becomes &ldquo;toán&rdquo;).
* Fixed an issue where textboxes inside webpages would not update their autocompletion lists after adding diacritics.
* Fixed an issue in rich text editors where diacritics were lost after undoing then redoing.
* The Mudim script is disabled by default, since Mudim is widespread and disabling it does not significantly impact performance.
* Unicode characters are now allowed in ignored textbox <acronym title="identifier" class="initialism">ID</acronym>s.
* Pressing Enter while focused on the <acronym title="identifier" class="initialism">ID</acronym> textbox adds the <acronym title="identifier" class="initialism">ID</acronym> to the list.
* Pressing Backspace or Delete while focused on the Ignored Textboxes list removes the selected textbox <acronym title="identifier" class="initialism">ID</acronym>s from the list.
* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> now checks a textbox&rsquo;s <code>name</code> in addition to its <acronym title="identifier" class="initialism">ID</acronym> when determining whether to ignore the textbox.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.290.xpi" type="application/x-xpinstall" rel="bookmark">20080728.290</a> (Saturday, February 7<sup>th</sup>, 2009)

* <strong>Fixed a security vulnerability that allowed malicious webpages to execute arbitrary JavaScript as privileged code.</strong>
* Improved performance when editing a multiline textbox with a large amount of text.
* Added experimental support for the <a href="https://addons.mozilla.org/en-US/firefox/addon/4687" rel="bookmark" title="Firefox Add-ons: IME and DiMENSiON"><acronym title="Input Method Editor">IME</acronym> and DiMENSiON</a> extension.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.280.xpi" type="application/x-xpinstall" rel="bookmark">20080728.280</a> (Saturday, January 17<sup>th</sup>, 2009)

* Added an option to allow diacritics in password boxes. Use caution when logging into a website using an accented password; the website may not handle Unicode passwords properly.
* Corrected the label for the option to use Telex while Auto is active.
* Fixed an issue where specialized textboxes would not update after editing a word that begins with an accented letter. Affected textboxes include the Find Bar and Location Bar in Firefox, as well as the Subject bar in Thunderbird.
* Fixed an issue where bookmark properties would not save when edited from within the Library.
* Tweaked some spelling rules to prevent invalid vowel sequences.
* Updated support for the latest BlueGriffon nightlies.
* Fixed editing in BlueGriffon&rsquo;s rich text editor with <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> enabled.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.265.xpi" type="application/x-xpinstall" rel="bookmark">20080728.265</a> (Monday, December 8<sup>th</sup>, 2008)

* Added support for Firefox 3.2 nightlies.
* Fixed an issue in preference windows where <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> prevents the initial pane from loading, due to <a href="https://bugzilla.mozilla.org/show_bug.cgi?id=330458" rel="bookmark" title="Bugzilla@Mozilla: Cannot dynamically load an overlay using document.loadOverlay until a previous overlay is completely loaded">Bug 330,458</a>.
* Fixed an issue that prevented the toolbar buttons from displaying.
* The toolbar buttons now appear disabled when <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> is turned off.
* <a href="http://xalo.vn/" hreflang="vi" rel="bookmark" lang="vi" xml:lang="vi">XaLộ</a>&rsquo;s version of <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> is now recognized and disabled.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.250.xpi" type="application/x-xpinstall" rel="bookmark">20080728.250</a> (Sunday, November 2<sup>nd</sup>, 2008)

* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> now works on all windows and dialog boxes in the supported applications, whether built-in or provided by third-party extensions.
* Added support for upcoming releases of <a href="http://www.mozilla.org/projects/calendar/sunbird/" rel="bookmark" title="mozilla.org: Mozilla Sunbird&reg;">Sunbird</a> 1.0 and <a href="http://www.spicebird.com/" rel="bookmark" title="Spicebird">Spicebird</a> 0.7.
* Added Edit&nbsp;&#x25b8; Vietnamese Input menu to most SeaMonkey windows.
* Reduced installer package size further by compressing JavaScript files. The original, uncompressed scripts can be found in <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>&rsquo;s <a href="http://version.1ec5.org/viewvc.cgi/avim/trunk/" rel="bookmark" title="1ec5.org ViewVC: avim trunk">Subversion repository</a>.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.237.xpi" type="application/x-xpinstall" rel="bookmark">20080728.237</a> (Thursday, October 23<sup>rd</sup>, 2008)

* Added functional support for SeaMonkey 2.0; the menus may not appear in some types of windows.
* Added support for Firefox 3.1 beta 1, Fennec, BlueGriffon, Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> 5 alpha 3, and the upcoming Songbird 1.0 release.
* Reduced installer package size to August 2008 levels.
* Corrected errors in the French localization.
* Fixed an issue where entering `dcd` and `dtd` resulted in &ldquo;<span lang="vi" xml:lang="vi">đc</span>&rdquo; and &ldquo;<span lang="vi" xml:lang="vi">đt</span>&rdquo;, respectively.
* Fixed an error in Zotero&rsquo;s Advanced Search dialog.
* Added support for gadgets in Google Toolbar 5.
* Added support for the ErrorZilla Plus, WebChunks, and pyshell extensions.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.217.xpi" type="application/x-xpinstall" rel="bookmark">20080728.217</a> (Sunday, September 21<sup>st</sup>, 2008)

* Fixed an issue that prevented certain textboxes from being ignored.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.210.xpi" type="application/x-xpinstall" rel="bookmark">20080728.210</a> (Tuesday, August 26<sup>th</sup>, 2008)

* Added rudimentary support for alpha versions of <a href="http://www.activestate.com/Products/komodo_ide/" rel="bookmark" title="ActiveState: Komodo IDE Overview">Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym></a> 5.0 and <a href="http://www.openkomodo.com/" rel="bookmark" title="Open Komodo">Komodo Edit</a> 5.0.
* Added support for the <a href="http://deepestsender.mozdev.org/" rel="bookmark" title="mozdev.org: Deepest Sender">Deepest Sender</a>, <a href="https://addons.mozilla.org/en-US/firefox/addon/3863" rel="bookmark" title="Firefox Add-ons: iMacros for Firefox">iMacros</a>, <a href="https://addons.mozilla.org/en-US/firefox/addon/1191" rel="bookmark" title="Firefox Add-ons: ReminderFox">ReminderFox</a>, and <a href="http://www.zotero.org/" rel="bookmark" title="Zotero">Zotero</a> extensions.
* Fixed removing diacritics by repeating them, this time for <acronym class="initialism">VNI</acronym> and <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>.
* Fixed an issue with <acronym title="VIetnamese Quoted-Readable">VIQR</acronym> and <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>* where entering <tt>o```</tt> added the tone mark back onto the vowel.
* Rich text editors can now be ignored by the <acronym title="identifier" class="initialism">ID</acronym>s of their container frames.
* Added support for the Add-ons Manager&rsquo;s search bar.
* Added support for Firebug and ScribeFire when opened in separate windows.
* Added support for search dialogs in Thunderbird.
* Added support for obscure types of textboxes, such as <acronym title="HyperText Markup Language" class="initialism">HTML</acronym>&rsquo;s <code>&lt;isindex></code> tag.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.195.xpi" type="application/x-xpinstall" rel="bookmark">20080728.195</a> (Saturday, August 16<sup>th</sup>, 2008)

* Added simplified and traditional Chinese localizations by <a href="http://stanford.edu/~kmisra/journal/" rel="bookmark" title="Journal();">Karan Misra</a>.
* Fixed removing diacritics by repeating them (<abbr title="exempli gratia" lang="la" xml:lang="la">e.g.</abbr>, entering `o^^` should produce <samp>o^</samp>).
* Relaxed the spelling rules further, allowing `p` at the beginning of a word. By request, `y` is also allowed where `i` would normally be used.
* Fixed an issue where &ldquo;uu&rdquo; (<i lang="vi" xml:lang="vi">ưu</i>, <i lang="vi" xml:lang="vi">uư</i>, <abbr title="et cetera" lang="la" xml:lang="la">etc.</abbr>) in the middle of a word was accepted.
* Fixed typos in the Spanish localization.
* The changelog is no longer included in packaged versions of this extension, to reduce download size. A history of changes to <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> can be viewed on this page.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.185.xpi" type="application/x-xpinstall" rel="bookmark">20080728.185</a> (Tuesday, August 12<sup>th</sup>, 2008)

* Fixed an issue where entering a tone mark after a word forced the entire word to lowercase.
* Relaxed spelling rules, since the spelling feature is intended to reject only words that would be unpronounceable in Vietnamese. `Ka`, `ko`, and `ku` are no longer rejected. Also, <i lang="vi" xml:lang="vi">gìn</i> is allowed again.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.181.xpi" type="application/x-xpinstall" rel="bookmark">20080728.181</a> (Sunday, August 10<sup>th</sup>, 2008)

* Added support for Pencil as a standalone application.
* Fixed the Ignore button, which remained disabled even when the adjacent textbox was filled out.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080728.177.xpi" type="application/x-xpinstall" rel="bookmark">20080728.177</a> (Sunday, August 10<sup>th</sup>, 2008)

* Added support for <a href="http://getsongbird.com/" rel="bookmark" title="Songbird Media Player">Songbird</a> and <a href="http://www.instantbird.com/" rel="bookmark" title="Instantbird">Instantbird</a>.
* Added support for alpha versions of Firefox 3.1.
* Added support for the <a href="https://addons.mozilla.org/en-US/firefox/addon/33" rel="bookmark" title="Firefox Add-ons: googlebar">googlebar</a>, <a href="https://addons.mozilla.org/en-US/firefox/addon/138" rel="bookmark" title="Firefox Add-ons: StumbleUpon">StumbleUpon</a>, and <a href="https://addons.mozilla.org/en-US/firefox/addon/216" rel="bookmark" title="Firefox Add-ons: JavaScript Debugger">Venkman</a> extensions.
* Rewrote core functions for increased performance.
* The first word typed into a rich textbox is no longer flipped around.
* Fixed an issue where words beginning with `z` were accepted.
* Words that begin with `q` but not `qu` are rejected. So are words that begin with `ka`, `ko`, or `ku`.
* Fixed an issue where special textboxes in Firefox, such as the search and find bars, could not be ignored.
* Fixed an issue where some in-page scripts would not be disabled. You may need to reset hidden preferences in <samp>about:config</samp> in order to have these scripts disabled.
* Added a &ldquo;Restore to Default&rdquo; button to the Ignored Textboxes tab of the preference panel.
* Fixed issues where the preference panel would not behave like a normal window in Mac <acronym title="Operating System" class="initialism">OS</acronym> <abbr title="Ten">X</abbr>. Now the menu bar remains visible, standard key combinations work, and <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> recognizes the panel&rsquo;s Textbox <acronym title="identifier" class="initialism">ID</acronym> textbox.
* <a href="http://github.com/tiendung/vinova/tree/master" rel="bookmark" title="GitHub: tiendung&rsquo;s vinova at master">Vinova</a> can now be automatically disabled on webpages via a hidden preference.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.139.xpi" type="application/x-xpinstall" rel="bookmark">20080224.139</a> (Tuesday, July 29<sup>th</sup>, 2008)

* Added French localization.
* Added support for beta versions of <a href="http://www.flock.com/" rel="bookmark" title="Flock Browser">Flock</a> 2.
* Added support for applications built atop <a href="http://labs.mozilla.com/projects/prism/" rel="bookmark" title="Mozilla Labs: Prism">Mozilla Prism</a> (WebRunner).
* Added support for alpha versions of <a href="http://www.mozillamessaging.com/en-US/thunderbird/" rel="bookmark" title="Mozilla Messaging: Thunderbird">Mozilla Thunderbird</a> 3.
* Single-line textboxes no longer jump to the beginning whenever adding diacritics to words.
* Fixed an issue where the script monitor would disable the extension when typing in the Bookmarks sidebar&rsquo;s filter bar.
* Fixed behavior on editable menulists (combo boxes), used in <a href="http://toolbar.google.com/" rel="bookmark" title="Google Toolbar for Firefox">Google Toolbar</a> and Firefox&rsquo;s Live Titles feature.
* Added support for editable trees.
* Reduced the number of undo/redo levels created when adding diacritics, speeding up typing in textboxes with lots of existing text.
* The preferences panel now displays correctly on the Mac even if <samp>general.useragent.locale</samp> has been modified.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.118.xpi" type="application/x-xpinstall" rel="bookmark">20080224.118</a> (Tuesday, July 15<sup>th</sup>, 2008)

* Added an option to allow words that begin with `dz` or `f`, even when spelling rules are enforced.
* Added support for more rich text editors, including Dojo&rsquo;s <a href="http://dojotoolkit.org/book/dojo-book-0-9/part-2-dijit/advanced-editing-and-display/editor-rich-text" rel="bookmark" title="The Dojo Toolkit: The Book of Dojo: Editor">Dijit.Editor</a>.
* Added support for disabling some versions of <a href="http://www.dactai.com/download.html" hreflang="vi-vn" rel="bookmark" title="Đắc Tài: Download MViet">MViet</a>.
* Added support for disabling the <a href="http://xvnkb.sourceforge.net/chim/" rel="bookmark" title="CHIM"><acronym title="CHuoi&rsquo;s Input Method">CHIM</acronym></a> and <a href="http://code.google.com/p/mudim/" hreflang="vi" rel="bookmark" title="Google Code: mudim"><acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym></a> scripts when typing in a webpage. The two scripts are not disabled by default.
* Added explicit menu items for switching to the previous and next input methods. Previously, keys for cycling methods would move around as the input method changed, but this approach caused problems in Mac <acronym title="Operating System" class="initialism">OS</acronym> <abbr title="Ten">X</abbr>.
* Options such as input method can no longer be changed when <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> is disabled. Before, the menu items for these options were disabled, but the keyboard shortcuts were still active.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.110.xpi" type="application/x-xpinstall" rel="bookmark">20080224.110</a> (Sunday, July 13<sup>th</sup>, 2008)

* Added a <dfn>script monitor</dfn>, which fixes compatibility issues with the <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>/<acronym title="HAO Input Method">HIM</acronym>, VietTyping, and VietUni scripts by turning off any instances of them when typing in a webpage.
* Added a preference to disable the script monitor, in case it causes performance issues.
* Forced ignored textbox <acronym title="identifier" class="initialism">ID</acronym>s to lowercase.
* The <acronym title="identifier" class="initialism">ID</acronym> textbox is now cleared after the <acronym title="identifier" class="initialism">ID</acronym> is ignored.
* Fixed encoding issues that prevented the Vietnamese locale from loading. (Thanks <span lang="vi" xml:lang="vi">Trần Xuân Huy</span>.)

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.96.xpi" type="application/x-xpinstall" rel="bookmark">20080224.96</a> (Saturday, July 5<sup>th</sup>, 2008)

* Fixed an issue where <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> wouldn&rsquo;t be turned off after the Disable <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> button is pressed.
* Added support for the <a href="https://addons.mozilla.org/en-US/firefox/addon/8487" rel="bookmark" title="Firefox Add-ons: Pencil">Pencil</a> extension.
* Fixed an issue where the status bar panel wouldn&rsquo;t work in <a href="https://addons.mozilla.org/en-US/firefox/addon/16" rel="bookmark" title="Firefox Add-ons: ChatZilla">ChatZilla</a>.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.93.xpi" type="application/x-xpinstall" rel="bookmark">20080224.93</a> (Friday, July 4<sup>th</sup>, 2008)

* Updated home page to point to 1ec5.org.
* Made ignored textbox <acronym title="identifier" class="initialism">ID</acronym>s case-insensitive.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.91.xpi" type="application/x-xpinstall" rel="bookmark">20080224.91</a> (Thursday, July 3<sup>rd</sup>, 2008)

* Added a warning that indicates when <a href="https://addons.mozilla.org/en-US/firefox/addon/mudim/" rel="bookmark" title="Firefox Add-ons: Mudim"><acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym></a> is enabled and turned on, along with a button to turn <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> off (as opposed to disabling the extension). <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> often interferes with <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>, since the two extensions serve the same purpose.
* Optimized the toolbar button images.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.87.xpi" type="application/x-xpinstall" rel="bookmark">20080224.87</a> (Wednesday, July 2<sup>nd</sup>, 2008)

* Added a preference window that currently covers all the options available through <samp>about:config</samp>.
* Added toolbar buttons for enabling and disabling <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> and for choosing the input method. The buttons can be added to the toolbar using the Customize Toolbar dialog box.
* Added support for <acronym title="Asynchronous JavaScript And XML">AJAX</acronym> applications like <a href="https://mail.google.com/" rel="bookmark" title="Gmail by Google">Gmail</a> and rich text editors like <a href="http://www.fckeditor.net/" rel="bookmark" title="FCKeditor">FCKeditor</a>. More testing is needed, however.
* Fixed issue where <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> would ignore words following certain punctuation characters, such as curly quotes and ellipses.
* Changed keyboard shortcut for toggling <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> to Ctrl+Alt+V (<span title="Option">⌥</span><span title="Command">⌘</span>V on the Mac) to avoid a collision with Adblock Plus.
* Added the Ctrl+: (<span title="Command">⌘</span>:) and Ctrl+; (<span title="Command">⌘</span>;) keyboard shortcuts to cycle back and forward through the input method list.
* Added the Ctrl+Alt+S (<span title="Option">⌥</span><span title="Command">⌘</span>S) keyboard shortcut to toggle the &ldquo;Enforce Spelling&rdquo; option.
* Added the Ctrl+Alt+; (<span title="Option">⌥</span><span title="Command">⌘</span>;) keyboard shortcut to toggle the &ldquo;Old Accents&rdquo; option.
* Removed the menu item to toggle the status bar panel, since it is redundant with the preference window now.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.66.xpi" type="application/x-xpinstall" rel="bookmark">20080224.66</a> (Thursday, June 19<sup>th</sup>, 2008)

* Fixed the checkbox menu items, which were completely broken.
* Added option to show and hide the status bar panel.

### Version <a href="http://avim.1ec5.org/downloads/avim-20080224.59.xpi" type="application/x-xpinstall" rel="bookmark">20080224.59</a> (Monday, June 16<sup>th</sup>, 2008)

* First release by <span lang="vi" xml:lang="vi">Minh Nguyễn</span>, based on a refactored codebase by <span lang="vi" xml:lang="vi">Hiếu Đặng</span>.
* Added support for Firefox 3 and removed support for Firefox 2.
* Replaced the status bar radio buttons with an unobtrusive popup menu.
* Added an identical menu under the Edit menu, for those who hide their status bars.
* Added support for windows other than the main browser window, including the Bookmark Properties dialog, the Library window, JavaScript <code>prompt()</code> dialogs, and any other <acronym title="XML User Interface Language">XUL</acronym> document affected by an overlay listed in <samp>chrome.manifest</samp>. The <samp>about:config</samp> filter bar and the Error Console code bar are not supported.
* Removed keyboard shortcuts that conflicted with built-in shortcuts and other extensions.
* Replaced the &ldquo;Off&rdquo; &ldquo;input method&rdquo; with a separate &ldquo;Enabled&rdquo; option.
* Added the Ctrl+Shift+V keyboard shortcut (<span title="Shift">⇧</span><span title="Command">⌘</span>V on the Mac) to toggle <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> on and off; this shortcut does not conflict with any built-in shortcuts, but does conflict with <a href="https://addons.mozilla.org/en-US/firefox/addon/1865" rel="bookmark" title="Firefox Add-ons: Adblock Plus">Adblock Plus</a>.
* Replaced the <samp>avim_prefs</samp> plain text preferences file with entries in Firefox&rsquo;s built-in preferences service. Users of previous versions will have to set their input method and other options again.
* Advanced options can be set using <samp>about:config</samp>. These options are: the <acronym title="identifier" class="initialism">ID</acronym>s of text boxes that <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> should ignore and the actual methods that comprise Auto.
* Ensured that any preference change is reflected in every open window, as well as windows opened from that point on.
* Localized into Spanish, because <span lang="vi" xml:lang="vi">Minh</span> knows Spanish.
* Localized into Vietnamese, in case Firefox ever gets an official translation into Vietnamese. One can hope&hellip;

### Version <a href="https://addons.mozilla.org/en-US/firefox/downloads/file/10359/avim-20061001-fx.xpi" type="application/x-xpinstall" rel="bookmark" title="Firefox Add-ons: AVIM 20061001">20061001</a> (Sunday, October 1<sup>st</sup>, 2006)

* Integrated with the latest version of the <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> script.

### Version <a href="https://addons.mozilla.org/en-US/firefox/downloads/file/10357/avim-20060714-fx.xpi" type="application/x-xpinstall" rel="bookmark" title="Firefox Add-ons: AVIM 20060714">20060714</a> (Friday, July 14<sup>th</sup>, 2006)

* Initial release by <span lang="vi" xml:lang="vi">Hiếu Đặng</span>.
