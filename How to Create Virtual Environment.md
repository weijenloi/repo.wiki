# How to create virtual environment (Windows)

1. Go to the root directory of the python project
   
   ```shell
   cd <path-to-your-project>
   ```

2. Create a Python 3 virtual environment

3. Open the cmd; shift + right click and open command window here
   
   ```shell
   python -m venv <your-env-name>
   ```

4. Activate the virtual environment
   
   ```shell
   cd venv/Scripts
   activate.bat
   ```


**Note: Make sure you are in the virtual environment throughout the project**

## Requirements

1. Install all the project requirements (to try-out this example)
   
   ```shell
   pip install -r requirements.txt
   ```

2. To create a list of requirements for your project
   
   ```shell
   pip freeze > requirements.txt
   ```