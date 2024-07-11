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
*NOTE*: The required libraries are already contained in this repository so there is no need action needed for this portion, this is just for reference.
* [Eigen](https://eigen.tuxfamily.org/index.php?title=Main_Page)
* [GLFW](https://www.glfw.org/)
* [GLEW](https://glew.sourceforge.net/)
* [OpenCV](https://opencv.org/)
# Clone the Repository
Navigate to the destination folder on your local machine and open the folder with 'Git Bash'. Next you will want to run the following command:
* `git clone https://github.com/riley-okeefe/Procedural-Terrains/` 
# Miscellaneous Steps