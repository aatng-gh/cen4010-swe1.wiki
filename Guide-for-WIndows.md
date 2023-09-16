Download and Install Docker for Windows: https://www.docker.com/

Restart your laptop.
Now run docker on your desktop by typing docker in the search bar. 
If there is error:
 
![image](https://github.com/aaronthangnguyen/cen4010-swe1/assets/120075419/bcbd320c-8918-48a5-b604-064aaa8c3f76)

Open up the terminal and type “wsl --update” and wait for updates.

Now close the docker (right-click the docker icon under the tray bar) and re-open it.
If the docker won’t close, use Task Manager to close it.
Download and Install Github
https://git-scm.com/download/win

Create a new folder anywhere you like:
"C:\Project"

In the Project folder, right-click and open in the terminal.

To verify Git is installed, type `git -v`; You should get output similar to

"git version 2.42.0.windows.2"

Now let’s clone the repository of our project
`git clone https://github.com/aaronthangnguyen/cen4010-swe1`

When it’s done, verify the repository by typing `ls` or `dir` The output should be:

> Directory: C:\Project

> Mode                 LastWriteTime         Length Name
> ----                 -------------         ------ ----
> d-----         9/16/2023   3:31 PM                cen4010-swe1

Now go inside the folder by typing “`cd thefolder`” such as “`cd cen4010-swe1`”. Your path should now appear similar as “C:\Project\cen4010-swe1>”

Now type “docker-compose up --build" and wait for the docker to run up.
After a while, it will be similar to the image below. 
![image](https://github.com/aaronthangnguyen/cen4010-swe1/assets/120075419/d4ffef57-e991-4029-84a1-d0d7ee5f4351)


Double-check your docker is running by going to Docker -> Container -> cen4010-sv -> both containers running like below:
 
Now you can check it by going to a web browser and typing http://locahost:8080/health”. If the output is like below, it means your server is running.
 
 
![image](https://github.com/aaronthangnguyen/cen4010-swe1/assets/120075419/9235c380-75aa-4602-bedb-cc3a05bcb6aa)
