
# The questions and fun facts
this is a multiple choice quiz represented by A, B and C

the structure of the questions look something like this

{question number}) {question} 
a) {option a}  
b) {option b}
c) {option c}
 
this would be an input and you would answer with the letter of the answer you picked 
for example if I thought the answer was "b) elephants" I would type in the input "b".

at the end of every question I included a fun fact for the user to learn more about the question, this would be repesented by a print statement

## the intro
in the intro I included a input to ask for the users name with a while loop that makes it so you cant enter nothing.
this is what the code for your name is...

name = input('what is your name?')
while name == '':
    print("you did not enter your name!")
    name = input('what is your name? ')

in the very beginning of the intro I also import 2 modules "OS and TIME"

OS - I use OS clear function to keep the quiz clean

TIME - I use TIME's sleep function to pause the code for a certain amount of time

together these two can be used to give the user some time to read the fun facts included in the quiz with "time.sleep" before clearing it with "os.clear"
example looks like this
Print('Hello world!')
time.sleep(6)
os.system("clear")

### lists
In the code I have 3 lists for the 
- answers (list_answer)
this list comprised of all the answers in the quiz which is ironic cause the answer for all the questions is the letter. "a"

- questions (list_questions)
this list holds all my questions used throughout the quiz.

- fun facts (list_fun_facts)   
this list holds all the questions featured after all the questions.













