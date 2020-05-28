waiter
==============================

## 1. [Usage](./waiter_usage)

## 2. Events

* EventIn
* EventPri
* EventOut
* EventErr
* EventHup
* EventNVal

## 3. `Waitable` 接口

* `EventRegister(*Entry, EventMask)` 注册一个 entry + event
* `EventUnregister(*Entry)` 删除 entry
* `Readiness(mask EventMask)` 事件是否 ready

#### `AlwaysReady`

* `Waitable` 的一个实现
* `Readiness(mask EventMask)` 永远返回 `true`

## 4. Waiter Entry

* 是 `ilist.Entry` 的扩展

#### 属性

* `Context` 存 ad hoc 数据
* `Callback` waiter entry 被 notify 时的回调

## 5. Waiter Queue

包括一个链表 `ilist.List`

### 方法

* `EventRegister(e *Entry, mask EventMask)` 把 一个 waiter + event 注册到 queue
* `EventUnregister(e *Entry)`
* `Notify(mask EventMask) ` 通知所有关注这个 event 的 waiter
* `Events() EventMask` 返回这个 queue 关注的所有 event
* `IsEmpty() bool`
