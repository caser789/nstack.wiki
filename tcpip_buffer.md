TCPIP Buffer
==============================

## 1. `View` class

* A slice of buffer

#### Method

1. `TrimFront(count int)` trim from front
2. `CapLength(length int)` 不可逆地减少容量

## 2. `VectorisedView` class

* A list of `View`

#### Method

1. `Size()`
2. `First()` returns the first View
3. `RemoveFirst()`
4. `TrimFront(count int)` trim all views
5. `copy()`
6. `CapLength(length int)` cap from the first view
