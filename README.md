# Thrift Store Simulation: Multithreaded Java

A concurrent simulation of a busy thrift store, where assistants and customers run as **separate threads** that share the same shelves, deliveries and sections at the same time.

## What it simulates

- **Deliveries** arrive with new items for different sections.
- **Assistants** (threads) collect items from deliveries and stock the sections.
- **Customers** (threads) browse sections, wait when items are out of stock and buy when they find something.
- **Statistics** record how long each assistant worked and what customers bought.

The program uses `synchronized` methods and shared state so the threads never corrupt the store's data. It's a hands-on exercise in thread safety and coordination.

## Running it

```bash
javac Main.java ThriftStore.java Assistant.java Customer.java Delivery.java Item.java Section.java Statistics.java
java Main 5 15 2 0.7
```

### Configuration parameters

| Argument | Example | Meaning |
|---|---|---|
| Assistants | `5` | Number of assistant threads stocking items and serving customers |
| Customers | `15` | Number of customer threads browsing, waiting and buying |
| Extra book sections | `2` | Book sections added on top of Electronics, Clothing, Furniture, Toys and Sporting Goods (7 sections in total) |
| Purchase probability | `0.7` | The chance a customer buys an item when they find one available (70%) |

## Tools

Java · multithreading · synchronisation


## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
