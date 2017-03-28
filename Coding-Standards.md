## Project style
* **_extern/** contains all the external code used within the project
* **build** has 2 subfolders - Linux and Windows - each one with its build tool; more information about how to build the project [here]()
* **data** contains all xml files
* **include** contains all header files
* **src** contains all source files

## Header files
All header files should have the extension .hpp and should start with `#pragma once` to prevent multiple inclusion.

The interface exposed in header should be separated from the implementation, which will be done in an associated .cpp with the same name.

## Design patterns implementation
### Singleton
```
class T {
	static T* singletonPtr;

	T();
	~T();

	T(const T&) = delete;
	void operator = (const T&) = delete;

public:
	static void Init();
};
```
```
T* T::singletonPtr = nullptr;

void T::Init() {
	if (singletonPtr == nullptr) {
		singletonPtr = new T();
	}
}

```