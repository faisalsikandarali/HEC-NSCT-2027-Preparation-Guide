# Computing Core Quick-Revision Cheat Sheet (HEC NSCT 2027 — Part A Section I)

> Practice 1,000+ topic-wise MCQs with explanations free at [nsctpreparation.com/practice](https://nsctpreparation.com/practice)

## 1. Data Structures & Algorithms (Big-O Reference)

| Algorithm / Structure | Best | Average | Worst | Space |
| :--- | :--- | :--- | :--- | :--- |
| Binary Search | `O(1)` | `O(log n)` | `O(log n)` | `O(1)` |
| Merge Sort | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` |
| Quick Sort | `O(n log n)` | `O(n log n)` | `O(n^2)` | `O(log n)` |
| Heap Sort | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` |
| Hash Table Lookup | `O(1)` | `O(1)` | `O(n)` | `O(n)` |
| BFS / DFS (Graph) | `O(V + E)` | `O(V + E)` | `O(V + E)` | `O(V)` |

## 2. Database Systems (Normalization & ACID)

- **1NF:** Atomic column values, no repeating groups.
- **2NF:** 1NF + no partial dependency on a composite primary key.
- **3NF:** 2NF + no transitive dependency (`A -> B -> C`).
- **BCNF:** Every determinant is a candidate key.
- **ACID:** Atomicity (all or nothing), Consistency (valid state), Isolation (concurrent safety), Durability (persisted after commit).

## 3. Operating Systems (Scheduling & Deadlocks)

- **Coffman's 4 Deadlock Conditions:** Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait.
- **Banker's Algorithm:** Deadlock avoidance by verifying a safe execution sequence.
- **Scheduling:** SJF/SRTF minimizes average waiting time; Round Robin prevents starvation using a time quantum.
- **Thrashing:** Excessive paging when working set exceeds available physical frames.

## 4. Computer Networks (OSI & TCP/IP)

- **Layer 3 (Network):** IP, ICMP, ARP, Routers, `/26` subnet mask = `255.255.255.192` (`62` usable hosts).
- **Layer 4 (Transport):** TCP (3-way handshake, reliable, ordered) vs UDP (connectionless, low overhead).
- **HTTP/HTTPS:** Port `80` / `443`; **DNS:** Port `53`; **SSH:** Port `22`.

## 5. OOP, Software Engineering & InfoSec

- **SOLID:** Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.
- **CIA Triad:** Confidentiality (encryption), Integrity (hashing/HMAC), Availability (redundancy/DDoS protection).
- **AI Search:** BFS (complete, optimal for unit cost), A* (`f(n) = g(n) + h(n)`, optimal if heuristic is admissible).

> Full interactive lessons + code examples: [nsctpreparation.com/learn](https://nsctpreparation.com/learn)
