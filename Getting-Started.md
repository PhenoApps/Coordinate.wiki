## Install

### Option 1: Android Studio

1. Install Android Studio: [https://developer.android.com/studio/install](https://developer.android.com/studio/install)
1. Start Android Studio, then use the toolbar to select `File` -> `New` -> `Project from Version Control`
1. Enter `https://github.com/PhenoApps/Coordinate.git`
1. Android Studio will clone Coordinate into its `AndroidStudioProjects` directory, and then prompt to open it in the existing window or in a new window.
1. Once opened, Coordinate can be explored using the navigation bar, edited in the editor window, and built via the build menu in the toolbar. 

### Option 2: Command Line

Install prerequisites:
* git (in order to clone the repository) 
* Java Development Kit (JDK) (in order to compile the java source code)

Clone the Coordinate repository:
```bash
git clone https://github.com/PhenoApps/Coordinate.git
```
Explore and edit the project using your preferred editor. Build the project using:
```bash
./gradlew build
```

## Documentation

The Markdown files and images in the `docs` subdirectory are used to assemble the user documentation. Anytime they are updated, a new Docsify build is generated and published to [coordinate.phenoapps.org](https://coordinate.phenoapps.org/). Sample grid and template files can be optionally imported when installing Coordinate.