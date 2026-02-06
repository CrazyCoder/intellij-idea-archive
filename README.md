## IntelliJ IDEA Archive

Early versions of IntelliJ IDEA from 2001 to 2002.

## Requirements

Needs JDK 1.3 to run. Recommended version: **jdk1.3.1_28**.

Download from the [Oracle Java SE 1.3 Archive](https://www.oracle.com/java/technologies/java-archive-javase-v13-downloads.html).

## License

User name: `IntelliJ Retro Fun`\
License key: `4bPJxwtcZA20WXmT`

Alternatively, copy the `idea.license` file from this repository into the `bin` subdirectory of your IDE installation.

![Easter Banner](screenshots/easter_banner.jpg)

## Running

Windows:
```cmd
cd <IDEA_HOME>\bin
set JAVA_HOME=<path\to\jdk1.3.1_28>
idea.bat
```

Linux:
```sh
cd <IDEA_HOME>/bin
export JAVA_HOME=<path/to/jdk1.3.1_28>
./idea.sh
```

## Troubleshooting

If you get an `OutOfMemoryError` on a modern system, increase the `-mx` option value in `idea.bat` or `idea.sh`. The defaults are `-mx128m` for version 1.0 and `-mx96m` for versions 2.x.

If the IDE crashes with `Assertion failed: glyph != NULL, file ../../../src/share/native/sun/awt/font/t2k/truetype.c, line 2133` when changing editor fonts, it's an old Java bug triggered by some system fonts. As a workaround, change the font manually in `<IDEA_HOME>\config\options\editor.xml`:
```xml
<option name="EDITOR_FONT_NAME" value="Courier" />
```

## IntelliJ IDEA 1.0.4 build 343 (Vista)

Released April 2001.

This version archive was shared internally by a JetBrains employee. Complete original sources are still not found (it was before JetBrains started to use version control systems).

JetBrains VSS (Visual SourceSafe) IntelliJ IDEA sources start from build 418 (May 2001). There is `Vista` project partial dump, but it doesn't have resources and build files (only source code).

Files: [idea-1_0_4.zip](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-1_0_4.zip)

![Editor](screenshots/1.0/editor.png)

<details>
<summary>More screenshots</summary>

![Logo](screenshots/1.0/idea-logo.gif)

![About](screenshots/1.0/about.png)

![Debugger](screenshots/1.0/debugger.png)

![Editor Settings](screenshots/1.0/editor-settings.png)

![Color Settings](screenshots/1.0/color-settings.png)

![Project Wizard](screenshots/1.0/new-project-wizard.png)

![Run Settings](screenshots/1.0/run-settings.png)

![Tip of the Day](screenshots/1.0/tip.png)

![New Class](screenshots/1.0/new-class.png)

![Context Menu](screenshots/1.0/context-menu.png)

![Refactoring Menu](screenshots/1.0/refactoring-menu.png)

![Search Menu](screenshots/1.0/search-menu.png)

![View Menu](screenshots/1.0/view-menu.png)

![Run Menu](screenshots/1.0/run-menu.png)

</details>

## IntelliJ IDEA 2.0.3 build 458 (Stella)

Released September 2001.

Files: [idea-2.0.3-458.tar.gz](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2.0.3-458.tar.gz), [idea-2.0.3-458.zip](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2.0.3-458.zip)

The original builds were lost and rebuilt from source code in February 2026. There may be slight differences, but you won't notice.

![Editor](screenshots/2.0/editor.png)

## IntelliJ IDEA 2.5.2 build 546 (Pandora)

Released March 2002.

Files: [idea-2.5.2-546.tar.gz](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2.5.2-546.tar.gz), [idea-2.5.2-546.zip](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2.5.2-546.zip)

The original builds were lost and rebuilt from source code in February 2026. There may be slight differences, but you won't notice.

![Editor](screenshots/2.5/editor.png)

<details>
<summary>More screenshots</summary>

![Colors](screenshots/2.5/options-colors.png)

![Code Style](screenshots/2.5/options-codestyle.png)

![File Types](screenshots/2.5/options-filetypes.png)

![Live Templates](screenshots/2.5/options-live-templates.png)

![Run Configuration](screenshots/2.5/run-config.png)

</details>

## IntelliJ IDEA 2.6 build 551 (Pandora)

Released May 2002.

Files: [idea-2.6-551.tar.gz](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2.6-551.tar.gz), [idea-2.6-551.zip](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2.6-551.zip), [idea-2_6.exe](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2_6.exe), [idea-2_6.jar](https://github.com/CrazyCoder/intellij-idea-archive/raw/refs/heads/main/idea-2_6.jar)

The original build 551 was lost and rebuilt from source code in February 2026. There may be slight differences, but you won't notice.

`idea-2_6.jar` and `idea-2_6.exe` are the original installers from web.archive.org and may not work on modern systems.

![Editor](screenshots/2.6/editor.png)

<details>
<summary>More screenshots</summary>

![Refactor Menu](screenshots/2.6/refactor-menu.png)

![Appearance](screenshots/2.6/options-appearance.png)

![Project Paths](screenshots/2.6/project-paths.png)

![Project Compiler](screenshots/2.6/project-compiler.png)

![Project Debugger](screenshots/2.6/project-debugger.png)

![Project CVS](screenshots/2.6/project-cvs.png)

![Project SourceSafe](screenshots/2.6/project-sourcesafe.png)

</details>

## Official Downloads

### IntelliJ IDEA 3.0.5

Download: [idea-3.0.5v2.zip](https://download.jetbrains.com/idea/idea-3.0.5v2.zip), [idea-3.0.5v2.exe](https://download.jetbrains.com/idea/idea-3.0.5v2.exe), [idea-3.0.5v2.tar.gz](https://download.jetbrains.com/idea/idea-3.0.5v2.tar.gz)

### IntelliJ IDEA 4.0.3

Download: [idea-4.0.3.zip](https://download.jetbrains.com/idea/idea-4.0.3.zip), [idea-4.0.3.exe](https://download.jetbrains.com/idea/idea-4.0.3.exe), [idea-4.0.3.tar.gz](https://download.jetbrains.com/idea/idea-4.0.3.tar.gz)

### IntelliJ IDEA 4.5.4

Download: [idea-4.5.4.zip](https://download.jetbrains.com/idea/idea-4.5.4.zip), [idea-4.5.4.exe](https://download.jetbrains.com/idea/idea-4.5.4.exe), [idea-4.5.4.tar.gz](https://download.jetbrains.com/idea/idea-4.5.4.tar.gz)

### IntelliJ IDEA 5.1.2

Download: [idea-5.1.2.zip](https://download.jetbrains.com/idea/idea-5.1.2.zip), [idea-5.1.2.exe](https://download.jetbrains.com/idea/idea-5.1.2.exe), [idea-5.1.2.tar.gz](https://download.jetbrains.com/idea/idea-5.1.2.tar.gz)

### IntelliJ IDEA 6.0.7

Download: [idea-6.0.7.zip](https://download.jetbrains.com/idea/idea-6.0.7.zip), [idea-6.0.7.exe](https://download.jetbrains.com/idea/idea-6.0.7.exe), [idea-6.0.7.tar.gz](https://download.jetbrains.com/idea/idea-6.0.7.tar.gz)

### IntelliJ IDEA 7.0.5

Download: [idea-7.0.5.zip](https://download.jetbrains.com/idea/idea-7.0.5.zip), [idea-7.0.5.exe](https://download.jetbrains.com/idea/idea-7.0.5.exe), [idea-7.0.5.tar.gz](https://download.jetbrains.com/idea/idea-7.0.5.tar.gz)

### IntelliJ IDEA 8.0.1

Download: [idea-8.0.1.zip](https://download.jetbrains.com/idea/idea-8.0.1.zip), [idea-8.0.1.exe](https://download.jetbrains.com/idea/idea-8.0.1.exe), [idea-8.0.1.tar.gz](https://download.jetbrains.com/idea/idea-8.0.1.tar.gz)

### IntelliJ IDEA 8.1.4

Download: [idea-8.1.4.zip](https://download.jetbrains.com/idea/idea-8.1.4.zip), [idea-8.1.4.exe](https://download.jetbrains.com/idea/idea-8.1.4.exe), [idea-8.1.4.tar.gz](https://download.jetbrains.com/idea/idea-8.1.4.tar.gz)

### IntelliJ IDEA 9.0.4

Community: [ideaIC-9.0.4.exe](https://download.jetbrains.com/idea/ideaIC-9.0.4.exe), [ideaIC-9.0.4.tar.gz](https://download.jetbrains.com/idea/ideaIC-9.0.4.tar.gz) (no zip)

Ultimate: [ideaIU-9.0.4-jdk15.zip](https://download.jetbrains.com/idea/ideaIU-9.0.4-jdk15.zip), [ideaIU-9.0.4.exe](https://download.jetbrains.com/idea/ideaIU-9.0.4.exe), [ideaIU-9.0.4.tar.gz](https://download.jetbrains.com/idea/ideaIU-9.0.4.tar.gz)

### IntelliJ IDEA 10.0.3

Community: [ideaIC-10.0.3.exe](https://download.jetbrains.com/idea/ideaIC-10.0.3.exe), [ideaIC-10.0.3.tar.gz](https://download.jetbrains.com/idea/ideaIC-10.0.3.tar.gz) (no zip)

Ultimate: [ideaIU-10.0.3.zip](https://download.jetbrains.com/idea/ideaIU-10.0.3.zip), [ideaIU-10.0.3.exe](https://download.jetbrains.com/idea/ideaIU-10.0.3.exe), [ideaIU-10.0.3.tar.gz](https://download.jetbrains.com/idea/ideaIU-10.0.3.tar.gz)

### IntelliJ IDEA 10.5.4

Community: [ideaIC-10.5.4.exe](https://download.jetbrains.com/idea/ideaIC-10.5.4.exe), [ideaIC-10.5.4.tar.gz](https://download.jetbrains.com/idea/ideaIC-10.5.4.tar.gz)

Ultimate: [ideaIU-10.5.4.zip](https://download.jetbrains.com/idea/ideaIU-10.5.4.zip), [ideaIU-10.5.4.exe](https://download.jetbrains.com/idea/ideaIU-10.5.4.exe), [ideaIU-10.5.4.tar.gz](https://download.jetbrains.com/idea/ideaIU-10.5.4.tar.gz)

### IntelliJ IDEA 11.0.2 and later

Download from the [JetBrains Other Versions](https://www.jetbrains.com/idea/download/other/#releases-2015) page.
