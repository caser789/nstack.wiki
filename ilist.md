ilist
==============================

## 1. `Linker` 接口

#### 方法

1. `Next() Linker`  方法返回下一个元素
2. `Prev() Linker`  方法返回前一个元素
3. `SetNext(Linker)`  方法设置下一个元素
4. `SetPrev(Linker)`  方法设置前一个元素

## 2. `List` 类

一个双向链表

#### 使用

```go
for e := list.Front(); e != nil; e = e.Next() {
    // Do something with e
}
```

#### 方法

##### action 方法

1. `Reset()` 重置链表
2. `PushFront(Linker)` 插入到头
3. `PushBack(Linker)` 插入到尾
4. `PushBackList(*List)` 在尾部插入一段链表
5. `InsertAfter(Linker, Linker)` 插入到节点后
6. `InsertBefore(Linker, Linker)` 插入到节点前
7. `Remove(Linker)` 删除节点

##### 属性方法

8. `Empty() bool` 是否为空

##### Getter Setter

9. `Front() Linker` 返回头节点
10. `Back() Linker` 返回尾节点

## 3. `Entry` 类

一个基础的 `Linker` 实现
