# Dependencies
## Windows
* Install [CMake](https://cmake.org/download/): CMake is a cross-platform open-source tool for managing the build process of software. Install the latest Windows x64 bit version under 'Binary distributions'.
* Install [Visual Studio Community 2022](https://visualstudio.microsoft.com/downloads/): Once installed you will want to open up Visual Studio and follow these steps:
> 1. On the right-hand side of the screen under 'Get started' click on 'continue without code'.
> 2. Find 'Tools' then click on 'Get Tools and Features'.
> 3. Once the Visual Studio Installer opens, navigate to 'Workloads' > 'Desktop & Mobile' then click the checkbox for 'Desktop development with C++'. This will install the MSVC compiler and necessary tools to compile the program.
> 4. Navigate to 'Individual components', search for 'C++ CMake tools for Windows' and click the checkbox.
> 5. Now you will want to click on 'Modify' in the bottom right hand corner to install the packages.
> *  You should now be good to go for this portion!  
* Install [Git](https://git-scm.com/downloads): This is the version control we will use to clone the repository to your local machine.
## Required Libraries
**NOTE**: The required libraries are already contained in this repository so there is no need action needed for this portion, this is just for reference.
* [Eigen](https://eigen.tuxfamily.org/index.php?title=Main_Page)
* [GLFW](https://www.glfw.org/)
* [GLEW](https://glew.sourceforge.net/)
* [OpenCV](https://opencv.org/)
# Clone the Repository
Navigate to the destination folder on your local machine and open the folder with 'Git Bash'. Next you will want to run the following command:
* `git clone https://github.com/riley-okeefe/Procedural-Terrains` 
# Building with Visual Studio
Follow these steps to build your Visual Studio solution file:
* Open up the Windows start menu and search for 'CMake', then open up the application.
* In the 'Where is the source' field click on 'Browse Source' and open up the source folder (in this case it would be the 'ProceduralTerrains' folder containing the code).
*  Create a folder called 'build' within the root of the source code folder.
* In the 'Where to build the binaries' field click on 'Browse Build' and get the location of the previously created 'build' folder. 
* Click 'Configure' and a pop-up will ask if you want to create the directory. Say yes, and then another pop-up will appear asking to specify the generator. Pick **Visual Studio 17 2022**. Leave the default selection to 'Use native compilers' and click 'Finish'.
* If all goes well, you will see no red messages with ERROR next to them. If this is the case, then click 'Generate'.
* Now go to the build folder and open the 'ProceduralTerrains.sln' file.
# Additional Steps
## move the Contents of the Textures folder
* Navigate to your root folder and find the 'Textures' folder inside the 'Mountains' folder.
* Copy all files inside the 'Textures' folder.
* Navigate to following location inside the root folder of your project C:\..\ProceduralTerrains\build\Mountains.
* Paste the contents of the textures folder inside the previously mentioned location.
* **NOTE**: This prevents errors related to the shaders not being able to find certain files.
