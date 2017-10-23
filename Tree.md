## 二叉查找树BST

> **定义：**一颗二叉查找树，其中每个节点都含有一个Comparable的键（和相关联的值）且每个节点的键都大于其左子树中任意节点的键值而小于右子树的任意节点的键。

BST的中序遍历结果为一个有序表。使用一个有序符号表的API：
```java
public interface IBinarySearchTree<Key extends Comparable<Key>, Value> {
    void put(Key key, Value value);
    Value get(Key key);
    void delete(Key key);
    boolean contains(Key key);
    boolean isEmpty();
    int size();
    Iterable<Key> keys();
    Key min();
    Key max();
    Key floor(Key key);
    Key ceiling(Key key);
    int rank(Key key);
    Key select(int k);
    void deleteMin();
    void deleteMax();
    int size(Key lo, Key hi);
    Iterator<Key> keys(Key lo, Key hi);
}
```
