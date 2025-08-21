
# 📘 README: Comparators in C++

## 🔹 What is a Comparator?

A **comparator** is a function that defines **custom sorting rules** for `std::sort` or other STL containers.

* By default, `std::sort` uses `a < b` (ascending order).
* A comparator allows you to **override** this rule.

👉 Signature:

```cpp
bool comparator(Type a, Type b);
```

* **Returns `true`** → `a` comes before `b`
* **Returns `false`** → `b` comes before `a`

---

## 🔹 Default Sort

```cpp
vector<int> v = {4, 1, 3, 2};
sort(v.begin(), v.end());  // Ascending
// Output: {1, 2, 3, 4}
```

---

## 🔹 Common Use Cases of Comparators

### 1️⃣ Sorting in Descending Order

```cpp
vector<int> v = {4, 1, 3, 2};
sort(v.begin(), v.end(), [](int a, int b){
    return a > b;   // larger first
});
// Output: {4, 3, 2, 1}
```

---

### 2️⃣ Sorting Strings (Lexicographical & Custom)

```cpp
vector<string> v = {"banana", "apple", "cherry"};
// Ascending lexicographical
sort(v.begin(), v.end());  
// Output: {"apple", "banana", "cherry"}

// Descending lexicographical
sort(v.begin(), v.end(), [](string &a, string &b){
    return a > b;
});
// Output: {"cherry", "banana", "apple"}
```

---

### 3️⃣ Sorting Pairs by First Element

```cpp
vector<pair<int,int>> v = {{3,5}, {1,2}, {4,1}};
sort(v.begin(), v.end(), [](auto &a, auto &b){
    return a.first < b.first;  
});
// Output: {(1,2), (3,5), (4,1)}
```

---

### 4️⃣ Sorting Pairs by Second Element

```cpp
vector<pair<int,int>> v = {{3,5}, {1,2}, {4,1}};
sort(v.begin(), v.end(), [](auto &a, auto &b){
    return a.second < b.second;  
});
// Output: {(4,1), (1,2), (3,5)}
```

---

### 5️⃣ Sorting Pairs by Frequency (Like Frequency Sort Problems)

```cpp
vector<pair<char,int>> v = {{'a',3}, {'b',1}, {'c',2}};
sort(v.begin(), v.end(), [](auto &a, auto &b){
    return a.second > b.second;  // Higher frequency first
});
// Output: {{'a',3}, {'c',2}, {'b',1}}
```

---

### 6️⃣ Sorting Custom Structs

```cpp
struct Student {
    string name;
    int marks;
};

vector<Student> v = {{"Alice",90}, {"Bob",75}, {"Charlie",85}};
sort(v.begin(), v.end(), [](Student &a, Student &b){
    return a.marks > b.marks;  // Sort by marks descending
});
// Output: Alice(90), Charlie(85), Bob(75)
```

---

### 7️⃣ Sorting by Multiple Conditions

```cpp
vector<pair<int,int>> v = {{1,3}, {2,3}, {1,2}};
sort(v.begin(), v.end(), [](auto &a, auto &b){
    if (a.second == b.second) 
        return a.first < b.first; // if second equal, sort by first
    return a.second < b.second;
});
// Output: {(1,2), (2,3), (1,3)}
```

---

### 8️⃣ Sorting in a `priority_queue` (Custom Comparator)

```cpp
struct Compare {
    bool operator()(int a, int b) {
        return a > b;  // Min-heap (smallest element on top)
    }
};
priority_queue<int, vector<int>, Compare> pq;
```

---

## 🔑 Key Takeaways

* `true` → keep order, `false` → swap
* Comparators let you sort **descending, by frequency, by length, by multiple fields** etc.
* Work with **integers, strings, pairs, vectors, structs, and STL containers**

---

🔥 With comparators, you can solve problems like:

* Sort Characters by Frequency
* Top K Frequent Elements
* Kth Largest Element
* Meeting Rooms / Intervals Sorting
* Custom Sorting of Strings / Structs
