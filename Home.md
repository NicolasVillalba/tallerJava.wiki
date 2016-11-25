
#Iterators

Iterators are objects that collections must have if they implements Iterable.

The iterator will be a separate object from the list, with a pointer into the list. This object is often defined by a private inner class or one that has package level access.

Iterator interface defines several methods to facilitate the traversal of collections with a nice and tidy API. Depending of the version of java they have two(java 8) method that are forced to implement:
**Iterator.hasNext()** and **Iterator.next()**.


`if (!hasNext()) throw new NoSuchElementException();`

Iterator.remove(); object may compromise integrity ;) to avoid it.

`throw new UnsupportedOperationException();`

they provide constant time access because the iterator moves and remember the last position otherwise List.get() must traversal the list any time for a given element. For list implemented with arrays this isn't important, they have random access anyway.

`for (int i = 0; i < items.size(); i++) {`

      `System.out.println(items.get(i));`

 `}`

Most better way

`Iterator<Integer> it = items.iterator();`

`while (it.hasNext()) {`

     `System.out.println(it.next());`

`}`