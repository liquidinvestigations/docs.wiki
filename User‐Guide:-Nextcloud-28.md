# User Documentation #
## Dealing with documents within Liquid Investigations ##
Liquid investigations uses two technologies to handle documents:


*  **Hoover**, requires the assistance of your **sysadmin**, who will index and make a collection of documents searchable and sharable for you. Ideal for **larger documents collections**.


*  **Nextcloud28**, requires one **admin user** per each news outlet to upload and create group files. Ideal for uploading and sharing **smaller collections of documents** that can be managed manually.


Integrating Nextcloud28 group folders into Hoover offers significant advantages, particularly due to Hoover's faceted search and OCR capabilities.

_Caveat:_
* _Only Nextcloud28 group folders can be pulled into Hoover!_
* _Only admins can change group folders!_

## Nextcloud28 Group Folders ##
You will automatically land on the ‘All files’ view. Here you will see two types of folders: 


![Individual Folder](https://github.com/liquidinvestigations/docs-img/blob/main/14LI.png) **Individual (personal) folders** can be  easily created by clicking the **+ New** button; Individual folders are private user folders and can’t be shared. These folders are not integrated with Hoover.

_Caveat: When naming folders, please use only ASCII characters_


![Group Folder](https://github.com/liquidinvestigations/docs-img/blob/main/1LI.jpng.jpg) **Group folders** (require admin privilege to be created); These are **project folders**. ONLY these folders can be shared and are connected to Hoover. 

_Caveat: When naming folders, please use only ASCII characters_


<img src="https://github.com/liquidinvestigations/docs-img/blob/main/2LI.png" width=400 align=center>

### Creating Group Folders

To create group folders please follow these steps:

1. Ignore the group folders tab on the left hand menu and go instead to your User icon on the right top corner and click on **‘Admin Settings’**

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/3LI.png" width=200 align=center>
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/4LI.png" width=200 align=center>

2. Go to the Admin > Overview menu and click on Group folders there.

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/5LI.png" width=200 align=center>
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/6LI.png" width=200 align=center>

3. Type in the name of your group folder and hit the ‘**Create’** button

_Caveat: When naming folders, please use only ASCII characters_

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/7LI.png" width=400 align=center>

4. Assign to your group folder the **group or circle** permissions you want by choosing the relevant groups from the group/circle drop down menu.

 _Caveat:  If you  don’t assign permissions, your group folder will not appear in the ‘All files’ view._

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/8LI.png" width=400 align=center>

### Creating User Groups

To create user groups please follow these steps:

1. Go to your User Profile on  the top right corner > Users and click on the **Groups +**
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/9LI.png" width=200 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />

2.Create the group of your choice, go to the **‘Active users’** tab and assign them to the group you want, by clicking on the **pencil** icon.

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/10LI.png" width=900 align=center>


## File Uploads ##
To upload files or directories into your folders go to the **‘All Files’** view and hit the **+New** button and then **Upload** files. Directories can be selected by using drag and drop.

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/11LI.png" width=600 align=center>

## Nextcloud28 File editor ##
In the **‘All Files’** view, click on the **+New** button  to open and choose various office type documents. An office like an editor will pop up. 

_Caveat: If you just created a new document and try to open it for the first time, you might encounter an error message. This is a known bug and can be fixed by just opening the file again._

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/12LI.png" width=200 align=center>
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/13LI.png" width=900 align=center>


## Feeding Nextcloud28 group folders into Hoover ##
Users can upload files into a group folder and a user admin can create a Hoover collection from that folder. It is possible to have many group folders for different groups. After the admin has added the collection to Hoover, it works like any other collections using Hoover. 

Below are the detailed steps to do so:

### Creating a new app password

An admin user will create a one-time per account token to link Nextcloud28 with Hoover

1. Go to Nextcloud28 > User Profile > Admin Settings > Security > Devices and sessions
2. Type in the ‘App name’ box your name

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/17LI.png" width=600 align=center>
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/15LI.png" width=400 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />

3.  Click on ‘Create new app password’ 
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/16LI.png" width=400 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />

4. Go to the Hoover admin page

5. Click on Users and choose your admin user name  (eg. admin.timișoara)
<img src="https://github.com/liquidinvestigations/docs-img/blob/main/18LI.png" width=600 align=center>

6. Scroll down, copy paste the newly created app password (eg. NYAa3-P3A3o-7AmmT-JftRz-RGmfb) in the **Web Dav** field & click **‘Save and Continue’**

_Caveat: When creating the Web Dav password, the Nextcloud28 group folder(s) associated with the admin user are added to the Hoover Nextcloud directory **after 5 mins**_

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/19LI.png" width=800 align=center>

### Connecting an existing Nextcloud28 group folder to Hoover

Please follow these steps:

1. Go to Hoover >**Nextcloud Directories** to check if the group folder of your choice (eg. GroupFolderAndreea) was added.

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/20LI.png" width=900 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />

2. Go to Hoover > **Nextcloud Collections** and hit the **+Add** button to  add your collection

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/21LI.png" width=300 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />

3.  Name your collection similar to  your NextCloud group folder, choose the appropriate directory and and click **‘Save and Continue’**

_Caveat: Hoover collection names need to be lowercase alphanumeric and at least 3 letters; Currently when selecting the directory the UI doesn’t show  you the full name. This is a bug (Issue #1205)_

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/22LI.png" width=600 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />

4. Go to Hoover > **Collections**, find your collection, give it a descriptive title and edit access controls.

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/23LI.png" width=800 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />


5. Congrats, your NextCloud28  group folder is now a searchable collection in Hoover! 

_Caveat:  Wait 5 mins for your folder to appear_

<img src="https://github.com/liquidinvestigations/docs-img/blob/main/24LI.png" width=600 align=center>

<BR CLEAR=”right” />

<BR CLEAR=”right” />



An extensive guide to Nextcloud is available here
https://docs.nextcloud.com/server/latest/user_manual/en/

***

<BR CLEAR=”left” />

Back to our detailed [User Guide](https://github.com/liquidinvestigations/docs/wiki/User-Guide).


