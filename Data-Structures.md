# Linear
## ArrayList 
ArrayList - linear collection based on an array with dynamic resize capabilities.

| №| Method|
| --- | --- |
| 1 | void Add(T dataItem) |
| 2 | void AddRange(IEnumerable<T> elements) |
| 3 | void AddRepeatedly(T value, int count) |
| 4 | void InsertAt(T dataItem, int index) |
| 5 | bool Remove(T dataItem) |
| 6 | void RemoveAt(int index) |
| 7 | void Clear() |
| 8 | void Resize(int newSize) |
| 9 | void Resize(int newSize, T defaultValue) |
| 10 | void ForEach(Action<T> action) |
| 11 | T[] ToArray() |
| 12 | List<T> ToList() |

## Stack
Stack - LIFO (last in - first out) collection based on an ArrayList

![Stack](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/Lifo_stack.svg/700px-Lifo_stack.svg.png)

**Methods**
| № | Method |
| --- | --- |
| 1 | void Push(T dataItem) |
| 2 | T Pop() |
| 3 | T[] ToArray() |
| 4 | string ToHumanReadable() |

**Properties**
| № | Property|
| --- | --- |
| 1 | int Count { get; } |
| 2 | bool IsEmpty { get; } |
| 3 | T Top { get; } |

## Queue
Stack - FIFO (first in - first out) collection based on an ArrayList

![Queue](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Data_Queue.svg/600px-Data_Queue.svg.png)

**Methods**
| №|  Method |
| --- | --- |
| 1 | Enqueue(T dataItem) |
| 2 | T Dequeue() |
| 3 | T[] ToArray() |
| 4 | string ToHumanReadable() |

**Properties**
| № | Property |
| --- | --- |
| 1 | int Count { get; } |
| 2 | bool IsEmpty { get; } |
| 3 | T Top { get; } |
