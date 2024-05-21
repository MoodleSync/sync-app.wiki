MoodleSync offers the possibility to upload videos to a generic Panopto Video Cloud, which then can be linked to a Moodle-course. 

## Setting-up a Panopto Video Cloud API-Client
In order to upload video files to a Panopto Video Cloud via MoodleSync, you need to create a so called API-Client. 

This can be done in the Panopto Ui: 
1. click in the top right corner of the Panopto web page to open a drop-down menu where you can find the "User Settings". 
2. Inside the "User Settings" go to "API-Clients" and choose "Create a new API-Client".
3. Add a name for your API-Client and leave the "Client-URL" empty. Furthermore choose the "Server-side Web Application", because this type doesn´t require to add your Panopto-Username and Panopto-Password into the application.
The fields "CORS Origin URL" and "Post Logout Redirect URL" can be left out. Add "http://localhost:9127/Callback" to the "Redirect URL".
4. Finally press "Create API Client" and save the shown "Client-Id" and "Client-Secret".

Further information regarding the API-Client setup can be found at the official Panopto support page: https://support.panopto.com/s/article/support-panopto-com-s-article-oauth2-client-setup

## Upload files to Panopto via MoodleSync

To use the file upload to a Panopto Video Cloud, first go into the MoodleSync settings and choose the Fileserver provider "Panopto".

Enter the Panopto Video Cloud URL and your personal "Client-Id" and "Client-Secret". Furthermore you can add a "Default directory", where all files can be uploaded to. You find the Id of a Panopto Folder in the Panopto Ui: go to the Panopto-Folders settings und choose "Manage". Here the "Folder-Id" is displayed.

Afterwards you can close the settings page. Choose a course where you have permissions to edit course-contents. The course should be shown and next to the "Section"-menu, another menu should appear, called "Panopto-Course".
Inside this menu you can choose with which "Panopto-directory" your Moodle-course should be synchronized to:
MoodleSync searches your Panopto-directories for a directory, which has the Moodle-courses name in its name. For example if the Moodle-course is called "MoodleSync example course", a Panopto-directory called "MoodleSync example course Summer Term 2024" will be shown. Futhermore you can choose your "Default directory", called "My Folder".


If now a file whoose format is specified in the "Fileserver file formats" is in your courses root-directory, MoodleSync will refresh the course and check for updates. **Note:** In order to find corresponding Moodle course-modules of type "URL", which link to  videos published at the Panopto Video Cloud in the selected Panopto-directory, MoodleSync checks the "Viewer-URLs" of the videos linked to and the course-modules creation dates.

You can upload a video to the panopto cloud if it is marked orange. Simply check the "Execute"-Box, customize name, position, visibility and availability and press the "Sync"-button. The upload starts and may take some time.

After a successful upload, the course will be refreshed and the videos "Viewer-URL" will be published in the corresponding Moodle-course.

**Note: You need to make sure that every course-participant in the dedicated Moodle-course has access to the used Panopto-directory. Otherwise they won´t be able to watch the video. There exist Moodle-plugins which will create a Panopto-directory for every Moodle-course and give access to the course-participants.**