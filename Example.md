[You can also view it here](https://github.com/BarPos/blib-es/tree/main/test-app/src)

main.cpp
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

TestEvent.h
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

TestEventListener.h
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