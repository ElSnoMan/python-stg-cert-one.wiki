You should already have your machine and project setup at this point. If not, make sure you do that first by following the instructions in this google doc:

[Machine and Project Setup](https://docs.google.com/document/d/1kT83D6PEf_x3U7z1TRD33dPOJ_z9JjZ7PZWdaIOLyMs/edit?usp=sharing)

## Download chromedriver

1. In the Terminal within PyCharm, run the following command to install `chromedriver`:

```bash
$ pip install chromedriver
```

2. This will install the `chromedriver` executable within the `venv` folder of your project.
    * You can also manually download this by going to https://sites.google.com/a/chromium.org/chromedriver/downloads
    * Make sure you download the version that matches your Chrome Browser's version
    * You will need to know the path where your chromedriver is in a future step

## Install Selenium

3. In the same Terminal, run the following command to install `selenium`:

```bash
$ pip install selenium
```

4. Add `selenium` to your `requirements.txt` file

## File Structure

5. Create a folder called `challenges` by right-clicking on the Project folder and selecting `New` > `Python Package`.
    * If the name of your repo is `python-autobots`, then the `python-autobots` folder is the Project folder. 
    * Anything within this folder (aka context) is considered to be at the **"Workspace Root"**.
6. Create a `conftest.py` file under your Workspace Root.

## Create an Instance of WebDriver to Drive our Automation

7. Within `conftest.py`, we'll make a **pytest fixture** called `driver`. Fixtures are how you can handle setups and teardowns for your tests.

```python
import pytest
from selenium import webdriver


@pytest.fixture
def driver():
    # code before yield is run Before Each test
    driver = webdriver.Chrome('path-to-chromedriver')
    yield driver
    # code after yield is run After Each test
    driver.quit()

```

8. Replace `'path-to-chromedriver'` with the relative path to where your chromedriver is from **Step 2**

## Write the First Test

9. Now create the test file under the `challenges` folder. Call it `test_challenge1.py`
10. In this test file, we'll create our first test function! Let’s call this `test_go_to_google` and use Selenium WebDriver to navigate to google.com and check that we got there successfully.

```python
def test_go_to_google(driver):
    driver.get(‘https://google.com’)
    assert ‘Google’ in driver.title
```

11. Run the test and by clicking the green `Play` button next the to the name of the test.
    * If a browser opens and navigates to Google, you’re done!
    * If you see errors, you probably need to update your file path in **Step 5** or you have a version mismatch.

## Things to Note

* Almost everything in Python is lowercase with words separated by underscores. This style is called `snake_case`
* `pip` is our package manager for Python. It works the same as npm for javascript or nuget for dotnet
* `pytest` is our testing framework that allows us to define functions as tests or fixtures. It also includes a powerful test runner that executes our tests and returns Pass or Fail
* We haven’t used any curly braces yet! Python uses **Spaces and Indentation** to organize code into code blocks following a line that ends with a colon ( : )
* We used the `driver` fixture by putting or “passing” it into the parenthesis of the test definition. This gives us access to Selenium’s WebDriver inside the test!
* Every test file must start with `test_` followed by whatever else
* Every test function must also start with `test_`. This is how pytest knows which functions are tests and fixtures!

