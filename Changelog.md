Note: Every release includes bug fixes. In most cases, these are not included in the changelog.

---

[MarkdownD 3.7.5](http://romanysoft.github.io/MarkdownD/versions.html#) - 2017-01-19

* [Bug] Fixed some code bugs.

---

[MarkdownD 3.7.4](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-12-21

* [Bug] Fixed some code bugs.
* [Bug} Fixed Mac Version, can't run on MacOSX 10.10.5

---
[MarkdownD 3.7.3](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-12-14

* [Bug] Fixed emojis could not display.
* [Bug} Fixed some core bugs.

---

[MarkdownD 3.7.2](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-12-05

* [Improvement] New Feature， support export to html file.
* [Bug] Fixed cache bugs.
* [Bug] Fixed restore bugs.
* [Bug] Fixed autosave bugs.
* [Bug] Fixed new/open/save/ file bugs.

---

[MarkdownD 3.7.1](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-11-07

* [Improvement] Re compile for macOS 10.12.1
* [Bug] Fixed some bugs.


---


[MarkdownD 3.6](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-08-12

* [Improvement] optimizing the piracy check.
* [Improvement] init launch width, height to [1366x768]
* [Improvement] Set the markdown editor default theme is "colorforth".
* [Improvement] Append new feature for repair the engine data is broken.
* [Bug] After installed, someone can't launch.
* [Bug] On Windows 10, close the MarkdownD application window, no effect.
* [Bug] Fixed drop files to MarkdownD workspace.
* [Bug] Fixed the hardware acceleration problems. [Disable]

---

[MarkdownD 3.5](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-07-30

* [Improvement] To optimize the way create markdown files.
* [Improvement] File optimized scheduling.
* [Bugs] Fix some bugs.

---

[MarkdownD 3.4](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-06-30

* Fixed: to the MarkdownD for windows version, it solved the problem when associated with .md file, the file can not be opened.
* Fixed: it deals with the problem, When editing Markdown text, the table content displays incomplete issue for the preview part, if we use the table element. [empty table preview](https://github.com/Romanysoft/MarkdownD/issues/3)
* Fixed: it solved the problem that when we export PDF files it has excess content
* Fixed:  When quit the MarkdownD, unsaved local file without prompt to save.
* Fixed: It deals with the issue that after one click of Common operation, it will become invalid.
* Improved: When we export PDF file, it will prompt the user to select the Markdown preview text only or the current operation contents.
* Improved: added a new feature, the editing Markdown file can be displayed in the File Manager
* Improved: optimized Markdown resources’ kernel loads.
* Improved: When you export a PDF file and the PDF file is being used by another program, it will pop-up error messages.
* FIX: to MarkdownD for windows version, when save a PDF file or a local file, the file selection dialog the default prompts’ file name is invalid.

---

[MarkdownD 3.3](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-06-12

* [Bugs] Fixed [Editor-Table click invalid bug](https://github.com/Romanysoft/MarkdownD/issues/2 "Editor-Table click invalid")
* [Upgrade] **Support Mark**
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_mark.gif)](www.romanysoft.com)
* [Upgrade] **Support Underline**
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_underline.gif)](www.romanysoft.com)
* [Upgrade] **Support task list tool**
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_incompletetask.gif)](www.romanysoft.com)
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_completetask.gif)](www.romanysoft.com)
* [Upgrade] **Support math tool**
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_math.gif)](www.romanysoft.com)
* [Upgrade] **Support flowchart tool**
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_flowchart.gif)](www.romanysoft.com)
* [Upgrade] **Support sequence Diagram tool**
[![](http://romanysoft.github.io/MarkdownD/images/changelog/3.3/editor_sequenceDiagram.gif)](www.romanysoft.com)




---

[MarkdownD 3.2](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-06-02

* [Bugs] Fixed some bugs.
* [Upgrade] Optimizing multilingual compatible mechanism
* [Bugs] Fixed in MacOSX 10.6-10.10.5, interface loading error problem


---

[MarkdownD 3.1](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-05-30

* [Upgrade] Upgrade interface style
* [Upgrade] Upgrade the KATEX component to V0.6.0.
* [Upgrade] Upgrade components : Jquery upgrades to 1.12.4
* [Upgrade] Upgrade components : utils.js upgraded
* [Upgrade] CodeMirror upgraded to 5.15.2
* [Upgrade] code-block upgrade language configuration
* [Upgrade] Optimize the Image plug-in
* [Improvement] Mark the current Markdown document being edited
* [Improvement] The workspace file listing, we canceled sorting by last editing time
* [Improvement] Eidtormd.js added before function . For example: before loading , before the change, preview, before full screen 
* [Improvement]In the editor’s work area, the title bar can realize fast switch the edit files.
* [Improvement]Change the style of the setting
* [Bug]Under the unwatch state , we also can preview, but without preview content. Solution: Before preview, open the live preview first , and then close.


---

[MarkdownD 3.0](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-05-03

* [Upgrade] It can enhance drag and drop capabilities, and distinguish file types and the current state of the page.
* [Upgrade] Workspace, supports drag and drop images and other documents to establish quick links and image preview.
* [Upgrade] PDF exports without displaying file names.
* [Upgrade] Strengthened Workspace Editor’s built-in functions.
* [Upgrade] Provide Simplified Chinese, Traditional Chinese, Japanese, German operation interface.
* [Fixed] Fixed the user interface layout confusing issue, when switch to other Markdown files.
* [Fixed] Fixed the preview area on the right layout error problem, when a current Markdown files which is in full-screen preview to switch to another Markdown document. 
* [Fixed] Fixed problems when preview Markdown files without navigation toolbar hidden.
* [Fixed] Fixed the problem of chaotic contents when Markdown files export to PDF.
* [Fixed] Support files which use [ "markdown", "md", "mkd", "markdown", "ron"] as extension names.
* [Fixed] Fixed the desktop notifications no pop problem.
* [Fixed] Fixed the drag and drop files into the workspace’s failure problem.
* [Fixed] File’s Change triggered message delivered repeatedly in a multi-file editing mode.


---

[MarkdownD 2.9](http://romanysoft.github.io/MarkdownD/versions.html#) - 2016-04-08

* [Upgrade]Markdown processing performance

---

[MarkdownD 2.8](http://romanysoft.github.io/MarkdownD/versions.html#)

* [Fixed]MarkdownD starts, quit unexpectedly
* [Upgrade]Export as pdf, then, reveal in finder
* [Fixed]The log file is too large
* [Fixed]Export as pdf, only export one page.

---

[MarkdownD 2.7](http://romanysoft.github.io/MarkdownD/versions.html#)

* [Upgrade]BS,Util Upgrade
* [Upgrade]NativeEngine Upgrade
* [Fixed]Fix the application menu bar disappearing after hiding and showing the window.
* [Fixed]Fix crash when freetype 2.6.3 is used in system.
* [Fixed]Fix the exit event of process object not reliable in renderer process.
* [Fixed]Fix crash when calling methods of downloadItem in will-download handler when event.preventDefault is called.

---

[MarkdownD 2.6](http://romanysoft.github.io/MarkdownD/versions.html#)

* [Upgrade]NativeEngine upgrade

---

[MarkdownD 2.5](http://romanysoft.github.io/MarkdownD/versions.html#)

* [Upgrade] Selector upgrade 1.2
* [Upgrade] Native Engine upgrade
* [Fixed] Fixed Engine menu config
* [Fixed] Fixed Quit menu item
* [Fixed] Fixed Print menu item


