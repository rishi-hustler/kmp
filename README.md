# 📘KMP Algorithm (Menu Driven, Java)

## 📌 Overview

The **Knuth–Morris–Pratt (KMP) Algorithm** is an efficient **string matching algorithm** that searches for a pattern within a text in **linear time**.

Unlike the naive approach, KMP avoids unnecessary comparisons by using information from previous matches.

This project provides a **menu-driven Java program** to:

* Search a pattern in a text
* Display the **LPS (Longest Prefix Suffix) array**

---

## 🚀 Algorithm Used

**KMP String Matching Algorithm**

### Key Idea:

* Preprocess the pattern to build the **LPS array**
* Use the LPS array to skip redundant comparisons

---

## 🧮 Time and Space Complexity

* **Preprocessing (LPS):** `O(M)`
* **Pattern Search:** `O(N)`
* **Overall Time:** `O(N + M)`
* **Space Complexity:** `O(M)`

Where:

* `N` = length of text
* `M` = length of pattern

---

## 🛠️ Requirements

* Java 8 or later
* Any Java IDE or command-line environment

---

## 📂 Project Structure

```
KMPMenuDriven.java
README.md
```

---

## ▶️ How to Run

1. Compile the program:

   ```bash
   javac KMPMenuDriven.java
   ```
2. Run the program:

   ```bash
   java KMPMenuDriven
   ```

---

## 📋 Menu Options

```
1. Search Pattern in Text
2. Display LPS Array
3. Exit
```

---

## ⌨️ Sample Input

```
Text:    ABABDABACDABABCABAB
Pattern: ABABCABAB
```

---

## ✅ Sample Output

```
Pattern found at index: 10
```

---

## 🧠 Key Concepts

* String Matching
* Prefix–Suffix Optimization
* Pattern Preprocessing
* Efficient Searching

---

## 🔧 Customization Ideas

* Add naive string matching for comparison
* Highlight all matching indices
* Case-insensitive search
* Convert to file-based input

---

## 📚 Applications

* Text editors (search functionality)
* DNA sequence matching
* Plagiarism detection
* Information retrieval systems

---

## 📝 License

Free to use for academic, learning, and interview preparation.

