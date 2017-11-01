## Background

When we write Appium tests traditionally, locators tend to get scattered around our tests and it becomes very difficult to maintain it. Now when we use Page Object concept, although it is the most recommended approach, it can still be a problem with maintenance when there are too many activities in an App. So in this scenario, Object repository approach is easy to maintain as there is generic way we can access the elements. This framework uses Object repository concept where all the user interactive elements are saved in their respective Activity classes and are declared in DeviceElement class.

## How does DeviceElement handles multiple elements?

The DeviceElement class saves all the elements available on current Activity in hierarchical structure. Instead of finding all the elements on driver, it is mandatory to have a root element of that Activity as parent and all it's interactive elements as it's child. Let's see an example of how to create DeviceElement of a Login Activity.

### How to create DeviceElement for Login Activity?

```java
                // This the root element as seen in Inspector.
		final DeviceElement login = DeviceElement.create ("Login")	// <- You can specify any name you want. This will be refered from our tests. It is case sensitive.
			.using (By.className ("UIAApplication"));	// <- Specify the locator you identified using the inspector.
    		// This is the child element of login created above.
		DeviceElement.create ("UserName")
			.parent (login)		// <- Specify the parent of this element.
			.index (1)		// <- Specify the index where this element will be found. can be skipped if there is only 1 element with the specified locator.
			.using (By.className ("UIATextField"));
    		// This is also the child element of login created above.
		DeviceElement.create ("Password")
			.parent (login)
			.using (By.className ("UIASecureTextField"));
    		// This is also the child element of login created above.
		DeviceElement.create ("Login")
			.parent (login)
			.using (By.name ("Sign In"));
		// returning the root element.
```