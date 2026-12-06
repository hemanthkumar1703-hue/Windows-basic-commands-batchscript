# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="411" height="39" alt="image" src="https://github.com/user-attachments/assets/08348d98-b840-46af-a08b-38c9e9f63b3d" />

## COMMAND AND OUTPUT
<img width="490" height="104" alt="image" src="https://github.com/user-attachments/assets/361bd7ab-2ea8-417a-a773-6200220f6c44" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="815" height="497" alt="image" src="https://github.com/user-attachments/assets/56e5f632-250f-4479-8763-dcf2cdcb7ad8" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="498" height="158" alt="image" src="https://github.com/user-attachments/assets/b679a567-f1cb-4ee0-8fac-a634f2136d7e" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="528" height="136" alt="image" src="https://github.com/user-attachments/assets/7b4c233e-fc12-40cb-8d34-3163ba53ba9a" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="461" height="238" alt="image" src="https://github.com/user-attachments/assets/ef0085c0-133d-475b-aa8b-ac4716c8aa8a" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="551" height="839" alt="image" src="https://github.com/user-attachments/assets/d96e0402-62c4-4603-9b62-bb23f01d7b09" />

List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="557" height="246" alt="image" src="https://github.com/user-attachments/assets/77018f82-c147-4114-a021-6e52ba6ec837" />

Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="422" height="134" alt="image" src="https://github.com/user-attachments/assets/04d906b8-05cd-4269-b053-5c948076c4d9" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT
<img width="601" height="246" alt="image" src="https://github.com/user-attachments/assets/91076448-565a-454f-ad05-2ee8a091245f" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT


<img width="409" height="168" alt="image" src="https://github.com/user-attachments/assets/63ea8714-6d2e-4467-abd4-2b91d529ab29" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="631" height="241" alt="image" src="https://github.com/user-attachments/assets/877aa0d5-c479-436f-bbe0-539facaa2a08" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="496" height="415" alt="image" src="https://github.com/user-attachments/assets/68d2cbf6-f1d8-4487-be55-3b813358463e" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.






# RESULT:
The commands/batch files are executed successfully.

