0. Follow the steps in [Building the project](Building-the-project)

1. (optional) I suggest creating a new workspace for this

1. Configure your JDK; I suggest using Java 8
    1. Window &#8594; Preferences &#8594; Gradle &#8594; Set the Java home &#8594; Apply and Close

1. Import projects: File &#8594; Import... &#8594; Gradle &#8594; Existing Gradle Project &#8594; Next> &#8594; Next> &#8594; Browse... &#8594; Select the root of this repo &#8594; Finish

1. Fix DaggerFeudalTacticsComponent not being recognized
    1. Right-click the "Feudal Tactics-core" project &#8594; Properties &#8594; Java Build Path &#8594; Add JARs... &#8594; Feudal Tachtics-core/build/libs/core*.jar
    1. This is more like a hack

1. Install plugins
   1. Help &#8594; Eclipse Marketplace... &#8594; Install the following: SpotBugs Eclipse plugin, Checkstyle Plug-in, SonarLint &#8594; restart

1. Configure Checkstyle
    1. Right-click the "Feudal Tactics-core" project &#8594; Properties --> Check "Checkstyle active for this project" &#8594; also make sure the local configuration included in the repo is used

1. Configure save actions
    1. Window &#8594; Preferences &#8594; Java &#8594; Editor &#8594; Save Actions &#8594; enable all &#8594; Apply and Close
1. Configure license header for new files
    1. Window &#8594; Preferences &#8594; Java &#8594; Code Templates &#8594; Code &#8594; New Java files &#8594; Edit...
    1. insert the following in the beginning `// SPDX-License-Identifier: GPL-3.0-or-later`, followed by an empty line
    1. OK &#8594; Apply and Close

1. Import run configurations
    1. File &#8594; Import &#8594; Run/Debug &#8594; Launch Configurations &#8594; Next > &#8594; Browse &#8594; Select the run_configs directory &#8594; Tick the configs you want to import &#8594; Finish