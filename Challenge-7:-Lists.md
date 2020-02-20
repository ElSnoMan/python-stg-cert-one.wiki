## Overview

Create test_challenge7.py and write a test that does the following:

1. Go to copart.com
2. Look at the Makes/Models section of the page
3. Create a `two-dimensional list` that stores the names of the Make/Model as well as their URLs
4. Check that each element in this list navigates to the correct page

## What is a two-dimensional list?

This is a **common** data structure, but it's defined as a list (or array) within a list.

```python
# two-dimensional example
list = [
    [0, 1],
    [2, 3],
    [4, 5]
]

print(list[0])     # [0, 1]
print(list[1][0])  # 2
```

## Tips

In the [code example](https://github.com/ElSnoMan/python-stg-cert-one/blob/master/challenges/test_challenge7.py), you see that I start with an empty list that I will be adding things to:

```python
# square brackets are used to work with lists
cards_with_urls = []
```

Then in a `for loop`, I can add or **append** objects to the list:

```python
for card in cards:
        name = card.find_element(By.TAG_NAME, 'img').get_attribute('alt')
        url = card.get_attribute('href')
        cards_with_urls.append([name, url])
```

> Observe that I am adding the list of `[name, url]` by passing that into `.append()`
