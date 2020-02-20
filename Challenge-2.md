## Overview

Create `test_challenge2.py` and write a test that does the following:

1. Go to copart.com
2. Search for "exotics"
3. Assert "PORSCHE" is in the list of cars on the Results Page

This challenge introduces you to our Application Under Test (AUT) which is https://copart.com, but you will be using a lot of the same pieces from [Challenge 1](https://github.com/ElSnoMan/python-stg-cert-one/wiki/Challenge-1:-First-Test-and-Assert).

The biggest difference is that you will need to "wait" for certain things to happen. For example, when you search "exotics", the next page has to load. The tricky thing is that even though the web page triggers different loading behaviors and claims to be loaded, that doesn't mean everything is fully rendered and visible to the user.

How can we make sure things are in a state where we can continue?

## WebDriverWait

This class, much like WebDriver and WebElement, gives you the ability to wait until a condition is True.

I did this in a pytest fixture inside the `conftest.py` file. Here's the complete code so you can see the imports as well:

```python
import pytest
from selenium import webdriver
from selenium.webdriver.support.wait import WebDriverWait


@pytest.fixture
def driver():
    # code before yield is run Before Each test
    # driver = webdriver.Chrome('../venv/chromedriver-Darwin')  # use file path if chromedriver is NOT in your PATH
    driver = webdriver.Chrome()  # Use this if your chromedriver is in your PATH
    yield driver
    # code after yield is run After Each test
    driver.quit()


@pytest.fixture
def wait(driver):
    """ WebDriverWait allows us to wait until a condition is True.
    For example, wait until an element is displayed
    """
    # timeout is the max number of seconds to wait for.
    return WebDriverWait(driver, timeout=10)
```

We can then use the `wait` fixture in our tests. The code example illustrates this:

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support import expected_conditions as EC


def test_search_example(driver, wait):
    driver.get('https://deckshop.pro')
    driver.find_element(By.ID, 'smartSearch').send_keys('ram' + Keys.ENTER)
    wait.until(EC.presence_of_element_located((By.XPATH, "//*[@id='smartResponse']//a[text()='Best decks']"))).click()
    header = driver.find_element(By.XPATH, "//*[text()='Best Clash Royale decks']")
    assert header.is_displayed()
```

## Expected Conditions

In the code example you can see that inside of `wait.until()` there is an `EC`. If you look at the imports, the last one imports `expected_conditions as EC`, so `EC` is just an alias.

`expected_conditions` provides ready to use functions like `title_contains()` that should cover most conditions.

> NOTE: You can create your own functions or even pass in lambdas, but that is more advanced and not needed to complete this challenge.