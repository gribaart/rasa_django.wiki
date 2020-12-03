Welcome to the rasa_django wiki!  
https://docs.google.com/document/d/1xCZ-Wx1NZ5ZZk3Hku4q_IRDXMug06fFHEY5U3569bl8/edit?usp=sharing

# Quick Rasa Installation  
You can install Rasa Open Source using pip (requires Python 3.6, 3.7 or 3.8).  
`pip3 install rasa`  

You are now ready to go! So what's next? You can create a new project by running  
`rasa init`  
  
## Possible Error / Ubuntu20:  
"Getting command not found: rasa on using rasa commands"  

I add ~/.local/bin to my $PATH in .bashrc, and It resolved the problem:  

Go to the home directory:  
`cd`  

Find your file location (for me it was ./.bashrc):  
`sudo find -name .bashrc` 
 
Open .bashrc by nano:  
`nano ./.bashrc`  

Add next code at the end of the file:  
`export PATH="$HOME/.local/bin:$PATH"`
  
Restart your shell.  

To start bot in cmd:  
`rasa shell`  
  

# Django  
  
django-admin start project project_name   
`~/<your_name>/myproject$ python3 manage.py createsuperuser`  
   
create app -> register in settings  
`~/<your_name>/myproject$ python3 manage.py startapp projectApp`  
  
start venv  
`~/<your_name>/venv/bin$ source activate`  
`~/<your_name>/myproject$ python3 manage.py runserver`  
  
# Rasa Django  
`rasa run -m models --enable-api --log-file out.log --cors "*"  --endpoints endpoints.yml --debug --auth-token None`  

`python3 manage.py runserver`  
  

# Model

![model](https://firebasestorage.googleapis.com/v0/b/copygeneral-f7c91.appspot.com/o/Untitled%20Diagram%20(2).jpg?alt=media&token=9dc65ed1-8f6e-41a9-a48a-6b84537a5ae2)



