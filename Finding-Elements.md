Strategies
----------

#### id
Use this when you know AutomationProperties.AutomationId attribute of an element.
```python
driver.find_element_by_id('SearchBar')
```

***

#### name
Use this when you know Name attribute of an element.
```python
driver.find_element_by_name('AddressLabel')
```

***

#### class name
Use this when you know ClassName attribute of an element.
```python
driver.find_element_by_class_name('MySuperTextBox')
```

***

#### xpath
One of the main reasons for using XPath is when you don’t have a suitable id or name attribute for the element you wish to locate. For more examples, see locators values in [feature-tests](https://github.com/2gis/Winium.Cruciatus/blob/master/src/TestApplications.Tests/WpfTestApplication.Tests/CheckFindByXPath.cs).
```python
driver.find_elements_by_xpath("*[starts-with(@Name, 'Element_')]")
```