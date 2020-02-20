## Overview

Within `test_challenge1.py`, write a new test that does the following:

1. Go to google.com
2. Search for “puppies”
3. Assert that the results page that loads has “puppies” in its title

## The Code Example

```python
def test_go_to_google(driver):
    driver.get('https://google.com')
    assert 'Google' in driver.title
```

> We created a `conftest.py` file at our workspace root to hold our [pytest fixtures](https://docs.pytest.org/en/latest/fixture.html). ([Here is the example conftest.py](https://github.com/ElSnoMan/python-stg-cert-one/blob/master/conftest.py))


## Selenium WebDriver

In Selenium, there are different objects and APIs (Application Programming Interface) that you'll be working with. As of right now, the main ones are:

* **WebDriver** - which is represented by the `driver` variable
* **WebElement** - which is the representation of an element on the web page

So far you have used `driver.get()` to navigate to a URL. Notice how when you type `driver.` you get a menu of all the actions (aka the WebDriver API) you can take with driver. There's a lot you can do!

You will see actions (aka **functions**) like:

* find_element()
* find_elements()
* get()
* save_screenshot()
* refresh()
* ...and more

You will also see **properties** that describe the `driver` or the current page like:

* title
* name
* current_url
* page_source
* ...and more

## WebElement

In order to interact with elements on a page, you need to **find** them first. To do this, start with `driver.find_element()` to get a single WebElement or `driver.find_elements()` to get a List of WebElement.

> There are actions like `driver.find_element_by_id()`, but I highly recommend not using them. Just trust us for now :)

`.find_element()` expects two arguments:

* **by** - This is the _strategy_ or _mechanism_ you're going to use. Are you going to find it `By.NAME` or `By.ID`?
* value - This is the _selector_ and is a string.

Together, this is called a **Locator**. For example: `(By.ID, 'elementID')`

### Locators

There are multiple locating strategies, but here are the ones you should use (in order):

1. ID
2. NAME
3. CSS_SELECTOR
4. XPATH

But how do you know what to use and when? That is something you will need to practice - a lot, but it's the bread and butter of Selenium and UI Automation.

1. To get started, open a new browser tab and go to https://www.deckshop.pro/

2. Let's find the `Cards` tab at the top of the page. Right-click on the tab to open a context menu and click on `Inspect`

3. This will open the Developer Tools and which show you the page's HTML. Take a look at the HTML element:

```html
<a
    class="nav-link"
    onclick="if (!window.__cfRLUnblockHandlers) return false; ga('send', 'event', { eventCategory: 'Main Menu', eventAction: 'Cards', eventLabel: &quot;en&quot;, eventValue: 0, transport: 'beacon' });"
    href="/card/"
>
    Cards
</a>
```

It looks pretty crazy, right? If we break down the _anatomy_ of this element, it won't seem too bad.

* First thing is the `<a`. This tells us that this element is an **anchor** element which usually means it's a link. `a` would be the `Tag` or `Tag Name` of the element!

* Then you see `class="nav-link"`. This is an **attribute** of the element. `class` is the attribute name and `"nav-link"` is the attribute value.

* `onclick` and `href` are attributes as well with values. Don't let the `onclick` attribute value scare you. It's a single string!

* Now we're at `> Cards </a>`. `Cards` is the inner text of the element and ultimately what you see as the tab to click on. `</a>` just shows where the end of the `<a>` element is.

4. Phew! Knowing how the anatomy of the element will help us as we decide on the Locator to use. We can see that the element does NOT have an `id` or `name` attribute, so we can't use those strategies. The next one would be `CSS_SELECTOR`.

### Find the WebElement

Before continuing, CSS and XPATH are like "mini languages" on their own because they have their own styles and syntax outside of Python. Here are some cheat sheets to help you as you practice finding elements:

CSS

* [Dev.to Community](https://dev.to/iggredible/css-selectors-cheatsheet-24bh)
* [Gamified Cheat Sheet 2](http://flukeout.github.io/)

XPATH

* [Dev Hints Cheat Sheet](https://devhints.io/xpath) (Also has css examples)


BACK TO IT

With the browser's Developer Tools focused, press ESC to open the `Console`. Inside this console, you can you write any javascript! In this case, we want to use locators to find our elements.

We'll start by using the above element's tag name which was `a`.

```javascript
$$("a") // returns all the `a` elements on the page
$("a")  // return the first `a` element on the page. This still is the wrong one...
```

This shows a lot of elements! If we only want the `Cards` tab, then we need to be more specific. Let's try adding more details to our query.

```javascript
$$("a[class='nav-link']") // returns all the `a` elements that have a `class` value of "nav-link"
```

This is still too many!

```javascript
$$("a[href='/card/']") // returned only one!
$$("a[href='/card/']")[0] // shows our Cards tab element 😄 
```

There we go! Now that we have our locator down, we can **copy** the selector string and put it into Python:

```python
# Find the element using what we did in the DevTools Console
cards_tab = driver.find_element(By.CSS_SELECTOR, "a[href='/card/']")

# Click on the element
cards_tab.click()
```

### WebElement Actions and Properties

Just like WebDriver, WebElements also have an API. You saw this when you did `cards_tab.` and a menu opened with all the available actions and properties. Here are some of them:

Actions

* click()
* send_keys() - simulates a user typing into a field or textbox
* is_displayed()
* submit()
* get_attribute()
* ...and more

Properties

* text
* tag_name
* ...and more

