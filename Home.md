## About the ey-mooc-grader-sfc application

This application will manage all your assignments for this course. Lets see its various commands and how to use them.



> Make sure you have downloaded the **ey-mooc-grader-sfc** application from the [Releases](https://github.com/eyantra/ey-mooc-grader-releases/releases/tag/v1.0.0-sfc) page.

> **Caution!** Before proceeding further, let's make sure the application has permissions to execute. Open Terminal and navigate to the directory where the application resides and run the following command:

```shell
$ sudo chmod u+x ey-mooc-grader-sfc
```

Now, lets run the application with the below statement. It will greet you with the list of available commands and the help message.

You will see an output as shown in Figure 1.

```shell
$ ./ey-mooc-grader-sfc
```

<center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_run.png" alt="grader_app_run"/></center>

Figure 1: Output of running ey-mooc-grader-sfc application

<br>

## Commands / Optional Arguments and their use

---

### 1. help

- This optional argument shows the list of available commands and how to run them.

- Run the following statement to see the output of **help** argument, you will see an output as shown in Figure 2.

  ```shell
  $ ./ey-mooc-grader-sfc -h
  ```

  OR

  ```shell
  $ ./ey-mooc-grader-sfc --help
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_help_arg.png" alt="grader_app_help_arg"/></center>

  Figure 2: Output of running ey-mooc-grader-sfc help argument

  <br>

- This argument can be used with other commands: **auth**, **check**, **status**, **open** and **update** to list down the syntax or format of using them. We will see this in further part of this document.



---

### 2. version

- This optional argument shows the current version of the ***ey-mooc-grader-sfc*** application.

- Run the following statement to see the output of **version** argument, you will see an output as shown in Figure 3.

  ```shell
  $ ./ey-mooc-grader-sfc -v
  ```

  OR

  ```shell
  $ ./ey-mooc-grader-sfc --version
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_version_arg.png" alt="grader_app_version_arg"/></center>

  Figure 3: Output of running ey-mooc-grader-sfc version argument

  <br>

- The current version of the application is **`1.0.0`**.

- For getting the latest version of application, you can use the **`update`** command described at the end.



---

### 3. auth

- This is used to authenticate the user (i.e. you) taking up the course.

- Let's run the **help** argument with the **auth** command and check the output. It will show the list of parameters you need to pass while calling the **auth** command, as shown in Figure 4.

  

  ```shell
  $ ./ey-mooc-grader-sfc auth -h
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_auth_cmd_help.png" alt="grader_app_auth_cmd_help"/></center>

  Figure 4: Output of running ey-mooc-grader-sfc help argument with auth command

  <br>

- So, the parameters are:

  - **email address** with ***-e*** OR ***--email*** argument
  - **password** with ***-p*** OR ***--password*** argument

  to authenticate yourself with MOOC portal. The application stores your credentials.

- This command also has **remove** parameter with ***-r*** OR ***--remove*** argument if you wish to remove your credentials from the application.

- Run the following statement to login and authenticate yourself with **auth** command without using the parameters. It will prompt you to enter email address and password, you will see an output as shown in Figure 5.

  

  ```shell
  $ ./ey-mooc-grader-sfc auth
  ```

  

  > **Note:** Make sure you have stable Internet connection before running this command.

- If the credentials entered were correct, it will respond with message: "<span style="color:green;">**AUTHENTICATED SUCCESSFULLY**</span>".

  > **Note:** Make sure you run the **auth** command to authenticate yourself before running the **check** and **status** command.

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_auth_cmd.png" alt="grader_app_auth_cmd"/></center>

  Figure 5: Output of authenticating yourself with ey-mooc-grader-sfc auth command


<br>

---

### 4. check

- This command is used to check and grade your solution of the assignment.

- Let's run the **help** argument with the **check** command and check the output. It will show the list of parameters you need to pass while calling the **check** command, as shown in Figure 6.

  

  ```shell
  $ ./ey-mooc-grader-sfc check -h
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_check_cmd_help.png" alt="grader_app_check_cmd_help"/></center>

  Figure 6: Output of running ey-mooc-grader-sfc help argument with check command

  <br>

- So, the parameters are:

  - **week number** with ***-w*** OR ***--week*** argument
  - **assignment number** with ***-a*** OR ***--assignment*** argument
  - **path of assignment solution file** argument

  to evaluate and grade your assignment solution.

- Run the following statement to grade and evalute your solution with **check** command without using the **-w** and **-a** parameters. It will prompt you to enter week number and assignment number, you will see an output as shown in Figure 7.

  

  ```shell
  $ ./ey-mooc-grader-sfc check Week_1/Assignment_1/assignment1.sh
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_check_cmd.png" alt="grader_app_check_cmd"/></center>

  Figure 7: Output of grading your solution with ey-mooc-grader-sfc check command

  <br>

- This will run your solution file against random test cases and grade it. Marks and appropriate remarks will be provided.

- The marks scored and remarks for that assignment and solution file (**`assignment1.sh`** in above Figure 7, for example) will also be uploaded on the MOOC portal.



---

### 5. status

- This command is used to verify the submission status of your MOOC assignments.

- Let's run the **help** argument with the **status** command and check the output. It will show the list of parameters you need to pass while calling the **status** command, as shown in Figure 8.

  

  ```shell
  $ ./ey-mooc-grader-sfc status -h
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_status_cmd_help.png" alt="grader_app_status_cmd_help"/></center>

  Figure 8: Output of running ey-mooc-grader-sfc help command with status

  <br>

- So, the parameters are:

  - **week number** with ***-w*** OR ***--week*** argument
  - **assignment number** with ***-a*** OR ***--assignment*** argument

  to verify your submission status for a particular assignment.

- Run the following statement to verify the submission status with **status** command without using the **-w** and **-a** parameters. It will prompt you to enter week number and assignment number, you will see an output as shown in Figure 9.

  

  ```shell
  $ ./ey-mooc-grader-sfc status
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_status_cmd.png" alt="grader_app_status_cmd"/></center>

  Figure 9: Output of grading your solution with ey-mooc-grader-sfc status command

  <br>

- The marks scored, remarks and the date and time of the latest submission made for a particular assignment using **check** command will be displayed.

- It will show the above output **only if** you have made a submission for that week's assignment using the **check** command, else it will display the message: "<span style="color:red;">**NO RECORDS FOUND. PLEASE RECHECK PARAMETERS OR CHECK STATUS ON THE PORTAL**</span>".



---

### 6. open

- This command is a feature to open the ***e-Yantra MOOC*** portal in your default browser.

- Run the following statement to open MOOC portal with **open** command. You will see an output as shown in Figure 10.

  

  ```shell
  $ ./ey-mooc-grader-sfc open
  ```

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_open_cmd.png" alt="grader_app_open_cmd"/></center>

  Figure 10: Output of opening the e-Yantra MOOC portal with ey-mooc-grader-sfc open command

<br>

---

### 7. update

- This command is to get the latest update of the ***ey-mooc-grader-sfc*** application.

- Run the following statement to fetch the latest update with **update** command.

  

  ```shell
  $ ./ey-mooc-grader-sfc update
  ```

  

- If there is no update available for the application, it will display the message (for example): "<span style="color:green;">**1.0.0 is the LATEST version of ey-mooc-grader-sfc**</span>" as in Figure 11.

  

  <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_update_cmd.png" alt="grader_app_update_cmd"/></center>

  Figure 11: Output of downloading the latest ey-mooc-grader-sfc application with update command

  <br>

- If a new update of the application exists, you will see an outptut as shown below. It will show the latest version number (**`1.1.0`** for example) and ask the user whether he/she wishes to download and update the application or not. The user will have to enter either **Y** or **n**.

  - If he/she enters **n**, you will see an output shown in Figure 12, where the application recommends to update itself for desirable results.

    

    <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_update_cmd_no_input.png" alt="grader_app_update_cmd_no_input"/></center>

    Figure 12: Output of denial to download the latest ey-mooc-grader-sfc application with update command

    <br>

  - If he/she enters **Y**, the new version of application gets downloaded and replaces the older version of **`ey-mooc-grader-sfc`** file. You will see an output as shown in Figure 13.

    

    <center><img src="https://raw.githubusercontent.com/kalindkaria/typora-md-assets/master/sfc_part1_mooc/assets/ey_mooc_grader_app/grader_app_update_cmd_yes_input.png" alt="grader_app_update_cmd_yes_input"/></center>

    Figure 13: Output of accepting to download the latest ey-mooc-grader-sfc application with update command

    <br>
    
    > Once the application of latest version is downloaded, make sure you set the permissions again for it to execute using the statement below.
    
    
    
    ```shell
    $ sudo chmod u+x ey-mooc-grader-sfc
    ```
    
    
    
  - You can verify whether the latest ***ey-mooc-grader-sfc*** application is downloaded by running the app with **version** argument.
  
    
  
    ```shell
    $ ./ey-mooc-grader-sfc -v
    ```
  
    OR
  
    ```shell
    $ ./ey-mooc-grader-sfc --version
    ```
