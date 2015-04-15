Winium.Desktop implements subset of [JSON Wire Protocol](https://code.google.com/p/selenium/wiki/JsonWireProtocol#Introduction)

Supported commands
------------------

#### NewSession
POST	/session	Create a new session.

***
#### Close
DELETE	/session/:sessionId/window	Close the associated application.

```py
driver.close()
```

***
#### FindElement
POST	/session/:sessionId/element	Search for an element on the page, starting from the desktop root.

See [[Finding Elements]] for supported strategies.

```py
# find by AutomationProperties.AutomationId
driver.find_element_by_id(id_)
# find by Name
driver.find_element_by_name(name)
```

***
#### FindElements
POST	/session/:sessionId/elements	Search for multiple elements on the page, starting from the desktop root.

See [[Finding Elements]] for supported strategies.

```py
driver.find_elements_by_class_name('System.Windows.Controls.TextBlock')
driver.find_elements_by_tag_name('System.Windows.Controls.TextBlock')

# find by AutomationProperties.AutomationId
driver.find_elements_by_id(id_) 
# find by Name
driver.find_elements_by_name(name)
```

***
#### FindChildElement
POST	/session/:sessionId/element/:id/element	Search for an element on the page, starting from the identified element.

See [[Finding Elements]] for supported strategies.

```py
parent = find_element_by_name(name1)
parent.find_element_by_id(id_)
# see FindElement above
```

***
#### FindChildElements
POST	/session/:sessionId/element/:id/elements	Search for multiple elements on the page, starting from the identified element.

```py
parent = find_element_by_name(name1)
parent.find_elements_by_name(name2)
# see FindElements above
```

***
#### ClickElement
POST	/session/:sessionId/element/:id/click	Click on an element.

```py
element.click()
```

***
#### GetElementText
GET	/session/:sessionId/element/:id/text	Returns the visible text for the element.

```py
element.text
```

***
#### SendKeysToElement
POST	/session/:sessionId/element/:id/value	Send a sequence of key strokes to an element.

```py
element.send_keys(text)
```

***
#### SendKeysToActiveElement
POST	/session/:sessionId/keys	Send a sequence of key strokes to active element.

```py
action = ActionChains(driver)
action.send_keys(text)
```

***
#### ClearElementText
POST	/session/:sessionId/element/:id/clear	Clear a text the element.

```py
element.clear()
```

***
#### GetElementAttribute
GET	/session/:sessionId/element/:id/attribute/:name	Get the value of an element's attribute. Supported attributes it is automation properties from [AutomationElementIdentifiers](https://msdn.microsoft.com/en-us/library/system.windows.automation.automationelementidentifiers(v=vs.110).aspx) class.

```py
# get by full property name
element.get_attribute('IsEnabledProperty')
# get by short property name
element.get_attribute('IsEnabled')
```