> This is development plan for core functionality of TypeScript Standard Library.

Note: Functionality is marked as completed only after it has been covered with tests.

### Version 0.0.1

Generic collection classes:

- [ ] `Enumerable<T>`
- [x] `Collection<T>`
- [ ] `KeyValueCollection<TKey, TValue>`
- [ ] `KeyValue<TKey, TValue>`
- [x] `List<T>`
- [ ] `Dictionary<TKey, TValue>`
- [ ] `Grouping<TKey, TItem>`
- [ ] `HashSet<T>`
- [ ] `ReadOnlyCollection<T>`
- [x] `Stack<T>`
- [x] `Queue<T>`

Exception classes:

- [x] `Exception`
- [x] `ArgumentNullException`
- [x] `ArgumentTypeException`
- [x] `IndexOutOfBoundsException`
- [x] `InvalidArgumentException`
- [x] `InvalidOperationException`
- [x] `MethodNotImplementedException`
- [x] `MissingKeyException`
- [x] `NullPointerException`
- [x] `OperationNotSupportedException`
- [x] `RangeException`

Event management classes:

- [x] `EventEmitter`
- [ ] `Event`

_Publish / subscribe_ pattern implementation:

- [x] `Dispatcher`

Abstract state container based on _Publish / subscribe_ pattern:

- [x] `StateContainer<TState>`

Runtime detection

