Welcome to the MoodleSync "Getting started" wiki! Here you will find a brief explanation on how to configure your Moodle-Platform to use MoodleSync, install the application and use it.

## Needed configurations of your Moodle-Platform
To use MoodleSync, the Moodle-Plugin "sync_service" must be installed. Download- and installation-instructions can be found in its GitHub reporsitory [here](https://github.com/MoodleSync/sync-plugin).
Furthermore use the instructions inside the [wiki](https://github.com/MoodleSync/sync-plugin/wiki/Installation-and-configuration) to configure your Moodle-Platform and give users the permissions to use the Moodle Plugin.

##  Installation and first steps
The easiest way to use the application is to download the ZIP-archive published with each release (MoodleSync-1.0.XX-windows-x86_64.zip). After unzipping the archive inside a dedicated directory, open the directory and start the application via the MoodleSync.exe.

After the application launched, the first step to do is to open the settings page via the button in the top right corner. The following settings must be set:
* Root directory: Please choose a directory in which the application will create sub-directories for each Moodle-course, that should be synchronized via the application.
* Moodle-Platform URL: Enter the URL of the used Moodle-Platform.
* Moodle-Platform Token: Insert your "Moodle Security Key", called "token" (depending on the specifications of your Moodle-Platform, you can either find your "token" in "user menu -> Settings -> Security keys - > Course Sync Extension Service" or an admin needs to generate it for you).
* Moodle-Platform File formats: Specify which files should be uploaded to the Moodle-Platform by adding the used file formats. Note: please use the given syntax by using commas and no spaces.
* Please ignore the fileserver settings.
* Futhermore you can choose if files with unknown fileformats should be displayed (note: they are disabled and cannot be synchronized).

Close the settings page by clicking the "close"-button. Now you can select one of your current or future Moode-courses with the help of the "Course"-menu. The whole course should be displayed. With the help of the "Section"-menu you can select if you want to see the whole Course ("Show all") or display only one course-section. 

## Functions
MoodleSync functions can be grouped in two parts: firstly there are functions that every course participant can use and which cannot modify the course but will help to display and archive the course. Secondly MoodleSync provides functions to modify the course-contents. Those functions are only available for course participants with modification permissions.

### Course participant functions
Course participants will have a reduced sight of the course. Files which are not available yet or which are hidden will not be displayed. Furthermore there are no modification options but the users can use the MoodleSync to download and archive the course.
* Download a single file:
* Donwload and archive a complete course:

**Please note: The course participant functions are all included in the "Moodle mobile web service"-external service, which is used by the Mobile App. This means that course participants do not need access to a security token from the "Course Sync Extension Service"-external service, nor is the Moodle Plugin "sync_service" needed to be installed.**


MoodleSync offers the possiblity to quickly and efficiently upload new files, update old files and customize the location of existing course-modules. Furthermore new course-sections can be added and modules can be moved.
* Upload new files: To upload new files, simply paste the file inside the course-sections subdirectory, which you can find inside the Rootdirectory. Note: The button in the top left corner will automaticly open the courses directory (1). After the file is inserted in the directory, the file should be displayed in the dedicated course-section inside the app (blue highlighted) (2). Now you can change the position inside the course-section via drag-and-drop and specify the visibility and availability options (7) of the created course-module, containing the file. Furthermore you can change the name of the course-module (8). Then select the files CheckBox "Execute" (6) and press the "Sync"-button to execute the synchronization. Afterwards a new course-module is created and positioned at the dedicated location. The course is automaticly refreshed in the application.
* Update existing files: In order to update already published files, paste the new file inside the course-sections subdirectory or change the exisisting file inside the directory. Inside the application, the file should be highlighted green (3). Afterwards you can customize the position, visibility or availability and execute the synchronization. **NOTE:** In order to work correctly, the names of the already uploaded file and the newer file need to be the same. Furthermore you should be aware that other course-module options, e.g. display-options or completion-options, will be deleted when the file is updated.
* Add and update folders: You can upload (4) and update (5) course-modules of the type "folder" the same way like files. Simply paste the directories you want to synchronize inside the course-sections subdirectory and customize the settings inside the app. After pressing the "Sync"-button, a new course-modul of type "folder" is created or the existing one is updated. **NOTE:** The app only uploads and recognizes files of the spezified Moodle-Platform File formats and it only possible to update files or add new ones to folders.
* Move exisiting modules: With the help of drag-and-drop you can change the position of exisiting course-modules (9). Simply move the module, check the "execute"-CheckBox and execute the synchronization. Note: There may be some (local) duplications if you move a course-module containing a "local" file inside another course-section.
* Adding a new course-section: By adding a new directory inside the courses subdirectory you can add a new section. The new section will be displayed at the bottom of the course inside the application (10). You can add it by checking the "execute"-CheckBox and executing the synchronization. Note: Due to an Moodle-intern functionality, Moodle might change the name of the following course-sections if they are numbered. This can cause some local problems with the course-sections subdirectories and can be prevented by not using automatically created sections.
* To support the utilization of the MoodleSync CI-Tool, you can determine the course-id and section-id by selecting a course-module inside the relevant section. The dedicated course-id and section-id are displayed at the bottom (11).

![Screenshot 2023-02-03-Edited](https://user-images.githubusercontent.com/84562485/222393625-29dc17db-54f2-47bf-905b-473faf30c2c2.png)
