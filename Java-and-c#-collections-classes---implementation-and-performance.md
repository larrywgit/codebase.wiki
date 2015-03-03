## List: care about index:
The unique function is identified by the parameter of index like: get(int Index)
    
***
      Type:
     Java:
     Array: T []
     ArrayList<T>/Vector<T> (resizeable array)
     c#:Array: T []
     List<T>(resizable array)
          Implement using Array(continious memory) - read more change structure less
     Time complexity
      read by index O(1)
     find: O(n)
     add: O(1) if without changing size, O(n) if need changing size
     remove: O(n)
     Type:
          Java:LinkedList <T>
          c#:  LinkedList <T>
     Implmented using linklist - read less change structure more
     Time complexity
          read by index O(n)
          find: O(n)
          add: O(1)
          remove:O(1)
## Set: care about uniqueness
          Type: (sorted)
               Java: Treeset <T>
               c#: SortedSet<T>
               Implemented  using red-black tree
               Time complexity
                    add: O(log n)
                    find: O(log n)
                    remove: O(log n)
          Type: (hash based)
               Java: HashSet <T>
               c#:    HashSet <T>
               Implmented  using hashcode
               Time complexity
                    add: O(1)
                    find: O(1)
                    remove: O(1)
### Map:care about unique identifier
            Type: (sorted)
               Java:TreeMap<K,T>
               c#:SortedDictionary<K,T>
               Implemented  using red-black tree
               Time complexity
                    add: O(log n)
                    find: O(log n)
                    remove: O(log n)
          Type: (hash based)
               Java: HashMap/Hashtable<K,T>
               c#:   Dictionary<K,T>
               Implmented  using hashcode
               Time complexity
                    add: O(1)
                    find: O(1)
                    remove: O(1)
Special note:
     1. Implementation of  hash based collection classes
The important conecept is the contract that if two object is returened true from comparision with eqaual(), their hashcode() must reture same.
HashMap in Java works on hashing principle. It is a data structure which allows us to store object and retrieve it in constant time O(1) provided we know the key. In hashing, hash functions are used to link key and value in HashMap. Objects are stored by callingput(key, value) method of HashMap and retrieved by calling get(key) method. When we call put method, hashcode() method of key object is called so that hash function of map can find a bucket location to store value object, which is actually index of internal array, known as table. HashMap internally store mapping in form of Map.Entry object which contains both key and value object. When you want to retrieve the object, you call get() method and again pass key object. This time again key object generate same hash code (it's mandatory for it to do so to retrieve object and that's why HashMap keys are immutable e.g. String) and we end up at same bucket location. If there is only one object then it is returned and that's your value object which you have stored earlier. Things get little tricky when collisions occurs. Since internal array of HashMap is of fixed size, and if you keep storing objects, at some point of time hash function will return same bucket location for two different keys, this is called collision in HashMap. In this case, a linked list is formed at that bucket location and new entry is stored as next node. If we try to retrieve object from this linked list, we need an extra check to search correct value, this is done by equals() method. Since each node contains an entry, HashMap keep comparing entry's key object with passed key using equals() and when it return true, Map returns corresponding value. Since searching in lined list is O(n) operation, in worst case hash collision reduce a map to linked list. This issue is recently addressed in Java 8 by replacing linked list to tree to search in O(logN) time.
     2.Using of TreeSet

package onlyfun.caterpillar;
import java.util.Comparator;
public class CustomComparator<T> implements Comparator<T> {
     public int compare(T o1, T o2) {
         if (((T) o1).equals(o2))
             return 0;
         return ((Comparable<T>) o1).compareTo((T) o2) * -1;
     }
}

在自訂的Comparator 中，如果兩個物件的順序相同會傳回 0 ，這在TreeSet 中表示兩個物件是同一個物件， TreeSet 要求傳入的物件必須實作 java.lang.Comparable 介面，範例中只是簡單的將原來 compareTo() 傳回的值乘以負一，如此在 TreeSet 中就可以簡單的讓排列順序相反。

在建構TreeSet 實例時一併指定自訂的 Comparator ，例如：

TreeSetDemo2.java
package onlyfun.caterpillar;
import java.util.*;
public class TreeSetDemo2 {
     public static void main(String[] args) {
         // 自訂Comparator
         Comparator<String> comparator =
                       new CustomComparator<String>();
         Set<String> set =
                       new TreeSet<String>(comparator);
         set.add("justin");
         set.add("caterpillar");
         set.add("momor");
         // 使用 enhanced for loop 顯示物件
         for(String name : set) {
             System.out.print(name + " ");
         }
         System.out.println();