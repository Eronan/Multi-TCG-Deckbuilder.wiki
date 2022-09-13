Welcome to the Multi-TCG-Deckbuilder wiki!

# Pre-Requisites
* Git (Desktop or Bash)
* Visual Studio
* Visual Studio WPF Packages

# Getting Started
## Setting up the Base Project
1. Open Visual Studio and Create a New Blank Solution.

![image](https://user-images.githubusercontent.com/16588572/189785927-d989457f-ac24-4d3c-be7d-3c3773a2a848.png)
![image](https://user-images.githubusercontent.com/16588572/189785956-ec79dc1c-ca1b-42a6-8ee6-6a41759b7bad.png)
2. Name your Solution, because this Project can be used for various Plug-Ins it is recommended to choose something generic but descriptive "Multi-TCG Deckbuilder Projects".

![image](https://user-images.githubusercontent.com/16588572/189786155-7bbddbe6-bd9c-4021-9432-97426298f077.png)
3. Open the Folder that Visual Studio has created.

![image](https://user-images.githubusercontent.com/16588572/189786303-518c7c98-9267-4390-80e9-600acc568b03.png)
![image](https://user-images.githubusercontent.com/16588572/189786343-812d0b62-217a-4a12-88d0-fffc6cef2ed1.png)
4. Open up Command Prompt or Git Bash from your Folder. `Type 'cmd' into the Address Bar`

![image](https://user-images.githubusercontent.com/16588572/189786472-2e9d7e6b-ddbf-4643-be86-05ab047f339f.png)
5. Run the following Command in Command Prompt. `git clone https://github.com/Eronan/Multi-TCG-Deckbuilder.git` This will create a new Folder with the Class Library and Test Application.

![image](https://user-images.githubusercontent.com/16588572/189786730-d9a829c1-22c6-460e-a9c6-7d7ad3854e2c.png)
6. From Visual Studio, Right Click on the Solution and select "Add a New Folder". This Folder will sort your Plug-In Projects from the Base Project. You can name it anything you want that explains these are not Plug-In Projects.

![image](https://user-images.githubusercontent.com/16588572/189786882-5ffc50fd-8c7b-4404-b311-164dcd971371.png)
![image](https://user-images.githubusercontent.com/16588572/189786911-8a211704-5efd-4ad2-a4ba-a9ba78c6d4f8.png)

7. Right-Click on the Folder and select "Add an Existing Project".

![image](https://user-images.githubusercontent.com/16588572/189786987-501a78ac-e889-4780-a929-3ab59b38c30b.png)
8. Navigate to the Folder Command Prompt created. Then, open the "Multi-TCG-Deckbuilder" Folder and open the "Multi-TCG-Deckbuilder.csproj" File.

![image](https://user-images.githubusercontent.com/16588572/189787048-d48fe261-2747-459e-8c5a-2e19935b3e78.png)
![image](https://user-images.githubusercontent.com/16588572/189787107-1b5c8c3c-605e-4196-8dac-fd2e98b0e5db.png)

9. Repeat Step 7 and 8 but this time open the "IGamePlugInBase" Folder and the "IGamePlugInBase.csproj" File instead.

![image](https://user-images.githubusercontent.com/16588572/189787266-a6217fa4-d00b-4562-b6cf-340a51e1d752.png)

## Creating a Plug-In.
Make sure you have performed the steps in "Setting up the Base Project" before performing this.
1. From your Visual Studio Solution, Right-Click on the Solution and create a New Folder. This will be the Folder for your New Plug-In. Name it after your Plug-In.

![image](https://user-images.githubusercontent.com/16588572/189787339-f5c32b8c-cd8c-4aef-bac8-f8bc3ffa05b8.png)
![image](https://user-images.githubusercontent.com/16588572/189787488-4ef1e882-a00c-445e-8d56-59e787198a04.png)
2. Right-Click on the Folder and select "Create > New Project".

![image](https://user-images.githubusercontent.com/16588572/189787556-781df90a-fc0b-4c70-85f0-5a00e4e4cb77.png)
3. Create a C# Class Library Project. Add another Folder Name to your Location, preferably named after the game your Plug-In is built for.
![image](https://user-images.githubusercontent.com/16588572/189788742-1d4a65e4-c748-4cd2-8c30-dcf9bca571db.png)
4. From the Project you created, Right-Click on "Dependencies" and select "Add Project Reference"

![image](https://user-images.githubusercontent.com/16588572/189787772-c0ea440b-c86f-4cf6-b579-907de2f41dbd.png)
5. In the Window that opens up, tick "IGamePlugInBase" and then press OK.

![image](https://user-images.githubusercontent.com/16588572/189787839-c41372f4-c1b6-473f-b9df-f73b40a6bac7.png)
6. Find "Class1.cs" and rename it after your Game/Plug-In.

![image](https://user-images.githubusercontent.com/16588572/189787956-ed7c7412-fb1d-4e17-b51a-1f1e9d1d1fc8.png)
![image](https://user-images.githubusercontent.com/16588572/189787968-b5ef045a-5353-4e22-a6d7-4ec8e35e5bb9.png)
7. Open the File and type " : IGamePlugIn" after the Class Name, and press Enter.

![image](https://user-images.githubusercontent.com/16588572/189788063-b150c0c6-6727-4ea7-ab91-47d60dd9dca2.png)
8. The text you added will be highlighted Red. Press "Alt+Enter" or "Ctrl+." to open a Menu.

![image](https://user-images.githubusercontent.com/16588572/189788157-95780f2f-7aa7-47b7-99a8-ba44b4303f4f.png)
9. Press Enter to allow it to make the changes.

![image](https://user-images.githubusercontent.com/16588572/189788210-17489a65-cdbe-40a0-ae6b-0b47839444c0.png)
10. From here you will have to define each Property of the Plug-In yourself. Find more information in [[IGamePlugIn]].

## Setting up your Plug-In with a Local Git Repository
This is an optional step, but useful for undoing your code changes in case you do something damaging. it also allows you to share your code to remote repositories like GitHub and GitLab which allow you to edit your code between multiple Computers. You must have completed "Creating a Plug-In" to perform these steps.
1. Open the Folder that was Created by Visual Studio for your Project.

![image](https://user-images.githubusercontent.com/16588572/189789244-8d9f9bd4-ba98-4c0b-9ca0-1a0610f50cc0.png)

2. Open up Command Prompt or Git Bash from the Folder. Run the Command `git init`.

3. To read how to turn your Local Repository with an Upstream Repository. `git push`, or you may open the Folder with GitHub Desktop.