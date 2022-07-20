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
| 5 | T Find(Predicate<T> searchMatch) |
| 6 | ArrayList<T> FindAll(Predicate<T> searchMatch) |
| 7 | void ForEach(Action<T> action) |
| 8 | ArrayList<T> GetRange(int startIndex, int count) |
| 9 | void InsertAt(T dataItem, int index) |
| 10 | bool Remove(T dataItem) |
| 11 | void RemoveAt(int index) |
| 12 | void Resize(int newSize) |
| 13 | void Resize(int newSize, T defaultValue) |
| 14 | T[] ToArray() |
| 15 | List<T> ToList() |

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
