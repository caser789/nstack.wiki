Usage of Waiter
==============================

## 使用1: 把 non-blocking 方法变为 blocking 方法

* o 是一个 waitable

```go
func (o *object) blockingRead(...) error {
    err := o.nonblockingRead(...)
    if err != ErrAgain {
        // Completed with no need to wait!
        return err
    }

    e := createOrGetWaiterEntry(...)
    o.EventRegister(&e, waiter.EventIn)
    defer o.EventUnregister(&e)

    // We need to try to read again after registration because the
    // object may have become readable between the last attempt to
    // read and read registration.
    err := o.nonblockingRead(...)
    if err == ErrAgain {
        wait()
        err = o.nonblockingRead(...)
    }

    return err
}

// Another goroutine needs to notify waiters when events happen. For example:

func(o *object) Write(...) ... {
    // Do write work.

    if oldDataAvailableSize == 0 && dataAvailableSize > 0 {
        // If no data was available and now some data is
        // available, the object became readable, so notify
        // potential waiters about this
        o.Notify(waiter.EventIn)
    }
}
```
