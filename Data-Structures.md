# Linear
## ArrayList 
ArrayList - linear collection based on an array with dynamic resize capabilities.

**Methods**
| №| Method|
| --- | --- |
| 1 | void Add(T dataItem) |
| 2 | void AddRange(IEnumerable<T> elements) |
| 3 | void AddRepeatedly(T value, int count) |
| 4 | void Clear() |
| 5 | bool Contains(T dataItem) |
| 6 | bool Contains(T dataItem, IEqualityComparer<T> comparer) |
| 7 | T Find(Predicate<T> searchMatch) |
| 8 | ArrayList<T> FindAll(Predicate<T> searchMatch) |
| 9 | void ForEach(Action<T> action) |
| 10 | ArrayList<T> GetRange(int startIndex, int count) |
| 11 | void InsertAt(T dataItem, int index) |
| 12 | bool Remove(T dataItem) |
| 13 | void RemoveAt(int index) |
| 14 | void Resize(int newSize) |
| 15 | void Resize(int newSize, T defaultValue) |
| 16 | void Reverse() |
| 17 | void Reverse(int startIndex, int count) |
| 18 | T[] ToArray() |
| 19 | List<T> ToList() |

**Properties**
| № | Property|
| --- | --- |
| 1 | int Count { get; } |
| 2 | int Capacity { get; } |
| 3 | bool IsEmpty { get; } |
| 4 | T First { get; } |
| 5 | T Last { get; } |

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

## Singly Linked List
