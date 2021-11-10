**1.Inputting value to a textbox and text area type fields in the page**
```` 
self.baseEvent.set_text_value({
	"selector":"css",
	"locator":"input[name=input_name]",
	"value":"my_value",
	"log_status": True,
	"time_delay": 1
})
```` 

Callback structure details:

| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|selector | `name` <br /> `css` <br /> `id` <br /> `class_name` <br /> `xpath` <br /> `link_text` | string(lowercase) | defined the element's attribute name <br /> Please see element selector's documentation [here](https://selenium-python.readthedocs.io/locating-elements.html)| YES |
|locator | E.g. my-class-name | string | should correspond to the value of the selector property| YES |
|value | E.g. my-value | string | value to be assign to the selected element/field | YES |
|log_status | `True` <br /> `False` | boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |


**2. Click or Select a field (e.g. buttons, radio button, checkboxes, hyperlink and etc.)**
```` 
self.baseEvent.click_element({
	"selector":"id",
	"locator":"add_btn",
	"log_status": True,
	"time_delay": 1
})
```` 
Callback structure details:

| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|selector | `name` <br /> `css` <br /> `id` <br /> `class_name` <br /> `xpath` <br /> `link_text` | string(lowercase) | defined the element's attribute name <br /> Please see element selector's documentation [here](https://selenium-python.readthedocs.io/locating-elements.html)| YES |
|locator | E.g. my-class-name | string | should correspond to the value of the selector property| YES |
|log_status | `True` <br /> `False` | boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |


**3. Selecting value from selection box**
```` 
self.baseEvent.set_option_value({
	"log_status": True,
	"selector":"class_name",
	"locator":"my_class_name",
	"value":"my_option_value"
	"time_delay": 1
})
```` 
Callback structure details:

| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|selector | `name` <br /> `css` <br /> `id` <br /> `class_name` <br /> `xpath` <br /> `link_text` | string(lowercase) | defined the element's attribute name <br /> Please see element selector's documentation [here](https://selenium-python.readthedocs.io/locating-elements.html)| YES |
|locator | E.g. my-class-name | string | should correspond to the value of the selector property| YES |
|value | E.g. my-value | string | value to be assign to the selected element/field | NO|
|log_status | `True` <br /> `False` | boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |



**4. Hover an element/menu**
```` 
self.baseEvent.mouse_over_element({
	"selector":"xpath",
	"locator":"//*[@id='the_menu']/li[2]",
	"log_status": True,
	"time_delay": 1
})
```` 
Callback structure details:

| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|selector | `name` <br /> `css` <br /> `id` <br /> `class_name` <br /> `xpath` <br /> `link_text` | string(lowercase) | defined the element's attribute name <br /> Please see element selector's documentation [here](https://selenium-python.readthedocs.io/locating-elements.html)| YES |
|locator | E.g. my-class-name | string | should correspond to the value of the selector property| YES |
|log_status | `True` <br /> `False` | boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |


**5. Getting a inner text value from the specified element**
````
my_variable = pagElement.get_inner_text({
	"selector":"name",
	"locator":"field_name",
	"log_status": True,
	"time_delay": 1
})
````
| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|selector | `name` <br /> `css` <br /> `id` <br /> `class_name` <br /> `xpath` <br /> `link_text` | string(lowercase) | defined the element's attribute name <br /> Please see element selector's documentation [here](https://selenium-python.readthedocs.io/locating-elements.html)| YES |
|locator | E.g. my-class-name | string | should correspond to the value of the selector property| YES |
|log_status | `True` <br /> `False` | boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |

**6. Getting an attribute value from the specified element**
````
my_variable = pagElement.get_inner_text({
	"selector":"name",
	"locator":"field_name",
	"log_status": True,
	"attribute":"value"
	"time_delay": 1
})
````
| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|selector | `name` <br /> `css` <br /> `id` <br /> `class_name` <br /> `xpath` <br /> `link_text` | string(lowercase) | defined the element's attribute name <br /> Please see element selector's documentation [here](https://selenium-python.readthedocs.io/locating-elements.html)| YES |
|locator | E.g. my-class-name | string | should correspond to the value of the selector property| YES |
|attribute | https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes  | string | name of the target attribute | YES |
|log_status | `True` <br /> `False` | boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |

**7. Generate a screenshot from the current page**
````
self.baseEvent.get_screenshot({
	"path": "my_screen_shot_sub_folder",
	"filename": "my_sample_file_name.png",
	"log_status": True
})
````
| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|path |  | string | specify a sub folder container for the screenshot(folder can be found inside `capture/`)  | NO |
|filename |  | string | specify the filename of the screenshot | NO |
|log_status | `True` <br /> `False` | Boolean | print an event status in the terminal | NO |
|time_delay | 1,2,3.. | integer | prevent from executing the event within the specified number of seconds | NO |

**8. Execute assertion logic**
````
self.assertEvent.statement({
	"operator" : "equal",
	"value": ["first value", "second value"],
	"message":"Sample assertion test message",
	"raise_error" : true
})
````
| Property name | Values | Value type | Property Description | Required |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|operator | `equal` <br /> `not_equal` <br /> `true` <br /> `false` <br /> `is` <br /> `is_not` <br /> `is_not_none` <br /> `in` <br /> `not_in` <br /> `is_instance` <br /> `not_is_instance` <br /> `almost_equal` <br /> `not_almost_equal` <br /> `greater` <br /> `greater_equal` <br /> `less` <br /> `less_equal` <br /> `regex` <br /> `not_regex` <br /> `count_equal`  | string(lowercase) | specify the operator method to be perform<br /> Please see full documentation of [unittest assert methods](https://docs.python.org/3/library/unittest.html) | YES |
|value | ["first value", "second value"] | array | values to be compare | YES |
|message | `True` <br /> `False` | String | optional message to be shown in the terminal | NO |
|raise_error | `True` <br /> `False` | Boolean | halt the testing when an assert error occur | NO |