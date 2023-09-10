In order to use the library you need to create an event class that inherits `blib::es::Event`

You can put any variable or function in the class.

Optionally you can override the `toString` function.

```cpp
#pragma once

#include <blib/EventSystem.h>

class TestEvent : public blib::es::Event {
public:
	TestEvent(std::string testString)
		:testString(testString) {}

	std::string testString;

	std::string toString() override {
		return "Test String: " + testString;
	}
};
```

After creating an event class you will need to create a event listener.

An listener needs to override two functions `void handle(blib::es::Event* event)` and `bool isEventType(blib::es::Event* event)`.

The `handle` function gets called when the event gets dispatched. You might notice that the function gets a `blib::es::Event*` as an argument instead of your event class. In order to access your variables and functions you need to cast `blib::es::Event*` to your event class. to do that use the `blib::es::EventListener::getEvent<Your event class>(blib::es::Event*)` static function.

`bool isEventType(blib::es::Event* event)` function is used to distinguish between different events. It is called after an event gets dispatched. If it returns true the `handle` function gets called. Unless you know what you are doing just put `return blib::es::EventListener::isEventType<Your event class>(event);` in it.

```cpp
#pragma once

#include <blib/EventSystem.h>

#include "TestEvent.h"

class TestEventListener : public blib::es::EventListener {
public:
	void handle(blib::es::Event* event) override {
		TestEvent* e = blib::es::EventListener::getEvent<TestEvent>(event);

		printf((e->toString() + "\n").c_str());
	}

	bool isEventType(blib::es::Event* event) override {
		return blib::es::EventListener::isEventType<TestEvent>(event);
	}
private:
};
```

After making an event and an event listener you need to register the listener and dispatch your first event.

To register an event you need to call `blib::es::EventDispatcher::registerEventListener(new YourEventClass())`

After registering an event you can dispatch it using `blib::es::EventDispatcher::dispatchEvent(new YourEventClass())`
```cpp
#include <iostream>

#include <blib/EventSystem.h>

#include "TestEventListener.h"

int main(int argc, char** argv) {
	blib::es::EventDispatcher::registerEventListener(new TestEventListener());

	blib::es::EventDispatcher::dispatchEvent(new TestEvent("Test Event"));

	return 0;
}
```

[See a full example](https://github.com/BarPos/blib-es/wiki/Example)