# Java LRU Cache

This project implements an **LRU (Least Recently Used) Cache** in Java using **HashMap** and **Doubly Linked List**.  
It is a **menu-driven, runtime input application** that demonstrates efficient cache design with **O(1) time complexity**.

## 🚀 Features

- **O(1) Get & Put Operations**
- **Runtime User Input (Menu Driven)**
- **Automatic LRU Eviction Policy**
- Uses **HashMap** for fast lookup
- Uses **Doubly Linked List** to maintain usage order
- Beginner-friendly and interview-ready implementation

## 🧠 How It Works

- **HashMap** stores key → node mapping for constant time access.
- **Doubly Linked List** maintains the order of usage.
  - Most Recently Used (MRU) → Front
  - Least Recently Used (LRU) → End
- When cache reaches its **capacity**, the **least recently used element is removed** automatically.

## 📦 Technologies Used

- Java
- Data Structures & Algorithms
- HashMap
- Doubly Linked List
