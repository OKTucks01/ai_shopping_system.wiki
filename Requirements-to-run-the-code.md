# 1.Clone the repo

''' git clone https://github.com/Siphesihle1/ai_shopping_system
cd ai_shopping_system '''

# Create and activate a python environment (you need to have python and virtualenv installed):

## Linux:

'''virtualenv venv
source venv/bin/activate'''

##Windows:

'''virtualenv venv
.\venv\bin\activate'''
##Add the the following lines to ./.git/info/exclude or .\.git\info\exclude

##Windows:

'''.\venv\
.\django_project\__pycache__\
.\ecommerce\__pycache__\
.\ecommerce\migrations\__pycache__\'''

##Linux:

'''./venv/
./django_project/__pycache__/
./ecommerce/__pycache__/
./ecommerce/migrations/__pycache__/'''

##Install all the required dependencies

'''pip install -r requirements.txt'''

##Go to settings.py and change the database connection and host details
       '''Change DATABASES["HOST"] from 'localhost' to '148.100.79.67'
        Change ALLOWED_HOSTS[0] from '148.100.86.67' to 'localhost'''

  '''  Run python manage.py runserver localhost:PORT'''
