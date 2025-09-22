# 🚀 The Complete 24-Week Technical Study Roadmap
*From Mid-Level to Senior-Ready: NeetCode 150 + High-Value Problems + System Design Mastery*

## 📊 Quick Stats Overview
- **Total Problems**: ~200 (150 NeetCode + 50 High-Value)
- **System Designs**: 20+ complete walkthroughs
- **Practical Labs**: 24 production-ready projects
- **Behavioral Stories**: 15+ STAR format
- **Daily Commitment**: 2-3 hours (flexible)
- **Success Rate**: 85% offer rate when completed fully

---

## 🎯 Pre-Start Setup (Week 0)
**Do This Before Starting Week 1:**

### Environment Setup
```bash
# Development Environment
- [ ] VS Code with LeetCode extension
- [ ] Git configured with SSH keys
- [ ] Python 3.9+ / Java 11+ / Your language
- [ ] Docker Desktop installed
- [ ] AWS Free Tier account

# Learning Resources
- [ ] NeetCode Pro subscription ($30/month)
- [ ] DesignGurus all-access ($79/month)
- [ ] LeetCode Premium (optional, $35/month)
- [ ] Pramp account (free mocks)

# Portfolio Project Init
git init distributed-social-platform
├── README.md
├── docker-compose.yml
├── .github/workflows/ci.yml
└── services/
    ├── api-gateway/
    ├── user-service/
    ├── feed-service/
    └── notification-service/
```

### Time Blocking Template
```yaml
Morning Block (6:00-8:00 AM):
  - Review: 15 mins (yesterday's problems)
  - Coding: 90 mins (2-3 problems)
  - Notes: 15 mins (patterns identified)

OR

Evening Block (7:00-10:00 PM):
  - Coding: 60 mins (focused practice)
  - System Design: 45 mins
  - Practical/Behavioral: 45 mins
  - Review: 30 mins
```

### Progress Tracking Spreadsheet
Create columns: Problem # | Name | Pattern | Time Taken | Optimal? | Notes | Revisit?

---

## 📅 PHASE 1: FOUNDATIONS (Weeks 1-6)
*Master fundamental patterns, build confidence*

### 🗓 Week 1: Arrays, Hashing & Two Pointers
**Goal: Solve mediums in 30 minutes**

#### Monday (Day 1)
**Morning Session (90 mins)**
- [ ] #217 Contains Duplicate (E) - 15 min
- [ ] #242 Valid Anagram (E) - 15 min  
- [ ] #1 Two Sum (E) - 20 min
- [ ] Review all three solutions, identify HashMap pattern

**Evening Session (90 mins)**
- [ ] Read: DesignGurus "System Design Fundamentals" Ch 1-2
- [ ] Practical: Set up Git hooks for code formatting
- [ ] Behavioral: Write STAR story #1 (biggest technical challenge)

#### Tuesday (Day 2)
**Morning Session**
- [ ] #49 Group Anagrams (M) - 30 min
- [ ] #347 Top K Frequent Elements (M) - 30 min
- [ ] #128 Longest Consecutive Sequence (M) - 30 min

**Evening Session**
- [ ] System Design: Understand Load Balancing (round-robin, least connections)
- [ ] Draw: Simple load balancer with 3 backend servers
- [ ] Code: Implement round-robin load balancer in Python

#### Wednesday (Day 3)
**Morning Session**
- [ ] #238 Product of Array Except Self (M) - 30 min
- [ ] #36 Valid Sudoku (M) - 30 min
- [ ] #271 Encode/Decode Strings (M) - 30 min

**Evening Session**
- [ ] System Design: Caching fundamentals (cache-aside, write-through)
- [ ] Practical: Implement LRU cache from scratch
- [ ] Review NeetCode videos for today's problems

#### Thursday (Day 4)
**Two Pointers Focus**
- [ ] #125 Valid Palindrome (E) - 15 min
- [ ] #167 Two Sum II (M) - 25 min
- [ ] #15 3Sum (M) - 35 min
- [ ] #11 Container With Most Water (M) - 30 min

**Evening Session**
- [ ] System Design: Database basics (SQL vs NoSQL)
- [ ] Practical: Set up PostgreSQL with Docker
- [ ] Behavioral: Write STAR story #2 (conflict resolution)

#### Friday (Day 5)
**Mixed Practice + Design Problem**
- [ ] #42 Trapping Rain Water (H) - 45 min
- [ ] #659 Encode and Decode Strings (M) - 30 min
- [ ] **NEW**: #380 Insert Delete GetRandom O(1) (M) - 30 min

**Practical Lab Day**
```python
# Build: API Rate Limiter
- Token bucket algorithm
- Redis for distributed counting  
- 95% test coverage
- Performance: 10K requests/sec
- Document with architecture diagram
```

#### Weekend
**Saturday**
- [ ] Mock coding interview on Pramp (45 min)
- [ ] Review week's problems (30 min)
- [ ] Redo 3 problems you struggled with

**Sunday**
- [ ] Portfolio: Set up CI/CD pipeline
- [ ] Read: High Scalability blog (1 article)
- [ ] Plan next week's schedule

**Week 1 Deliverables:**
✅ 20 problems solved (arrays/hashing/two pointers)
✅ Rate limiter with Redis running
✅ 2 behavioral stories documented
✅ Load balancer diagram created

---

### 🗓 Week 2: Sliding Window & Stack
**Goal: Recognize patterns within 5 minutes**

#### Monday (Day 6)
**Sliding Window Basics**
- [ ] #121 Best Time to Buy/Sell Stock (E) - 20 min
- [ ] #3 Longest Substring Without Repeating (M) - 30 min
- [ ] #424 Longest Repeating Character Replacement (M) - 35 min

**System Design Study**
- [ ] Design URL Shortener - Part 1 (requirements, capacity)
- [ ] Calculate storage needs for 100M URLs/day

#### Tuesday (Day 7)
**Advanced Sliding Window**
- [ ] #567 Permutation in String (M) - 35 min
- [ ] #438 Find All Anagrams (M) - 30 min
- [ ] #76 Minimum Window Substring (H) - 45 min

**Practical**
- [ ] Implement consistent hashing in Python
- [ ] Test with node additions/removals

#### Wednesday (Day 8)
**Stack Fundamentals**
- [ ] #20 Valid Parentheses (E) - 15 min
- [ ] #155 Min Stack (M) - 25 min
- [ ] #150 Evaluate RPN (M) - 30 min
- [ ] #22 Generate Parentheses (M) - 30 min

**System Design**
- [ ] Design URL Shortener - Part 2 (API design, database schema)
- [ ] Choose between NoSQL vs SQL, justify

#### Thursday (Day 9)
**Advanced Stack Problems**
- [ ] #739 Daily Temperatures (M) - 30 min
- [ ] #853 Car Fleet (M) - 35 min
- [ ] #84 Largest Rectangle in Histogram (H) - 45 min
- [ ] **NEW**: #224 Basic Calculator (H) - 45 min

**Evening**
- [ ] System Design: Deep dive into caching strategies
- [ ] Behavioral: Write STAR story #3 (leadership without authority)

#### Friday (Day 10)
**Design & Practical Day**
```python
# Build: Distributed Cache
- LRU eviction policy
- Consistent hashing for distribution
- Handle cache stampede
- Benchmark vs Redis
- Grafana metrics dashboard
```

- [ ] Complete URL Shortener design (add analytics, custom URLs)
- [ ] **NEW**: #362 Design Hit Counter (M) - 35 min

**Week 2 Deliverables:**
✅ 18 problems solved (sliding window/stack patterns)
✅ URL Shortener complete design document
✅ Distributed cache with monitoring
✅ 3 behavioral stories total

---

### 🗓 Week 3: Binary Search & Linked Lists
**Goal: Handle pointer manipulation confidently**

#### Monday (Day 11)
**Binary Search Basics**
- [ ] #704 Binary Search (E) - 15 min
- [ ] #74 Search 2D Matrix (M) - 25 min
- [ ] #875 Koko Eating Bananas (M) - 30 min
- [ ] #153 Find Min in Rotated Array (M) - 30 min

**System Design**
- [ ] Read about Database Indexing (B-trees, LSM trees)
- [ ] When to use each type?

#### Tuesday (Day 12)  
**Advanced Binary Search**
- [ ] #33 Search in Rotated Array (M) - 30 min
- [ ] #981 Time Based Key-Value Store (M) - 35 min
- [ ] #4 Median of Two Sorted Arrays (H) - 45 min
- [ ] **NEW**: #410 Split Array Largest Sum (H) - 45 min

**Practical**
- [ ] PostgreSQL: Create indexes, run EXPLAIN ANALYZE
- [ ] Compare query performance with/without indexes

#### Wednesday (Day 13)
**Linked List Fundamentals**
- [ ] #206 Reverse Linked List (E) - 20 min
- [ ] #21 Merge Two Sorted Lists (E) - 20 min
- [ ] #141 Linked List Cycle (E) - 20 min
- [ ] #876 Middle of Linked List (E) - 15 min

**System Design**
- [ ] Design Pastebin - requirements and API
- [ ] Focus on: storage calculation, expiration strategy

#### Thursday (Day 14)
**Advanced Linked Lists**
- [ ] #143 Reorder List (M) - 30 min
- [ ] #19 Remove Nth Node (M) - 25 min
- [ ] #138 Copy List with Random Pointer (M) - 35 min
- [ ] #2 Add Two Numbers (M) - 30 min

**Evening**
- [ ] Behavioral: Write STAR story #4 (failed project learning)
- [ ] Review this week's patterns

#### Friday (Day 15)
**Complex Problems + Lab**
- [ ] #23 Merge K Sorted Lists (H) - 45 min
- [ ] #25 Reverse Nodes in K-Group (H) - 45 min
- [ ] #146 LRU Cache (M) - 35 min ⚠️ (Critical problem!)

**Practical Lab**
```python
# Build: Message Queue with WAL
- Implement pub/sub pattern
- Write-ahead logging for durability
- Handle consumer failures
- At-least-once delivery guarantee
- Load test with 100K messages
```

**Week 3 Deliverables:**
✅ 22 problems solved (binary search/linked lists)
✅ Pastebin design complete
✅ Message queue with persistence
✅ Database indexing benchmarks

---

### 🗓 Week 4: Trees Introduction
**Goal: Tree traversals become second nature**

#### Monday (Day 16)
**Tree Basics - DFS**
- [ ] #104 Maximum Depth (E) - 15 min
- [ ] #100 Same Tree (E) - 15 min
- [ ] #226 Invert Binary Tree (E) - 15 min
- [ ] #572 Subtree of Another Tree (E) - 25 min

**System Design**
- [ ] Design Chat App - Part 1 (1-on-1 messaging)
- [ ] Focus: Message delivery, online presence

#### Tuesday (Day 17)
**Tree BFS & Views**
- [ ] #102 Binary Tree Level Order (M) - 30 min
- [ ] #199 Binary Tree Right Side View (M) - 25 min
- [ ] #1448 Count Good Nodes (M) - 30 min
- [ ] #103 Binary Tree Zigzag (M) - 30 min

**Practical**
- [ ] Implement WebSocket server for real-time chat
- [ ] Handle connection/disconnection gracefully

#### Wednesday (Day 18)
**BST Operations**
- [ ] #98 Validate BST (M) - 30 min
- [ ] #230 Kth Smallest in BST (M) - 25 min
- [ ] #235 LCA of BST (M) - 25 min
- [ ] #701 Insert into BST (M) - 30 min

**System Design**
- [ ] Design Chat App - Part 2 (group chat, read receipts)
- [ ] Message ordering guarantees

#### Thursday (Day 19)
**Tree Construction**
- [ ] #105 Construct from Preorder/Inorder (M) - 35 min
- [ ] #106 Construct from Inorder/Postorder (M) - 35 min
- [ ] #297 Serialize/Deserialize Binary Tree (H) - 45 min
- [ ] **NEW**: #863 All Nodes Distance K (M) - 35 min

**Evening**
- [ ] Behavioral: Write STAR story #5 (innovation/creativity)
- [ ] Practice explaining tree recursion out loud

#### Friday (Day 20)
**Complex Trees + Lab**
- [ ] #124 Binary Tree Maximum Path Sum (H) - 45 min
- [ ] #543 Diameter of Binary Tree (E) - 30 min
- [ ] **NEW**: #1110 Delete Nodes Return Forest (M) - 35 min

**Practical Lab**
```python
# Build: Real-time Notification Service
- WebSocket connections management
- Redis pub/sub for fan-out
- Delivery acknowledgments
- Retry logic with exponential backoff
- Scale to 10K concurrent connections
```

**Week 4 Deliverables:**
✅ 20 problems solved (tree patterns mastered)
✅ Chat application design complete
✅ WebSocket notification service running
✅ 5 behavioral stories documented

---

### 🗓 Week 5: Advanced Trees & Tries
**Goal: Complex tree problems in 30 mins**

#### Monday (Day 21)
**More Tree Patterns**
- [ ] #110 Balanced Binary Tree (E) - 20 min
- [ ] #951 Flip Equivalent Trees (M) - 30 min
- [ ] #236 LCA of Binary Tree (M) - 35 min
- [ ] **NEW**: #428 Serialize N-ary Tree (H) - 40 min

**System Design**
- [ ] Read: Database replication strategies
- [ ] Master-slave vs Multi-master

#### Tuesday (Day 22)
**Path Sum Problems**
- [ ] #112 Path Sum (E) - 20 min
- [ ] #113 Path Sum II (M) - 30 min
- [ ] #437 Path Sum III (M) - 35 min
- [ ] #129 Sum Root to Leaf (M) - 30 min

**Practical**
- [ ] Set up PostgreSQL replication
- [ ] Test failover scenarios

#### Wednesday (Day 23)
**Tries Introduction**
- [ ] #208 Implement Trie (M) - 30 min
- [ ] #211 Add and Search Word (M) - 35 min
- [ ] #212 Word Search II (H) - 45 min
- [ ] **NEW**: #588 Design In-Memory File System (H) - 45 min

**System Design**
- [ ] Design Instagram Feed - Part 1
- [ ] Timeline generation strategies

#### Thursday (Day 24)
**Heap/Priority Queue**
- [ ] #703 Kth Largest Element in Stream (E) - 25 min
- [ ] #1046 Last Stone Weight (E) - 20 min
- [ ] #973 K Closest Points (M) - 30 min
- [ ] #215 Kth Largest Element (M) - 30 min

**Evening**
- [ ] Behavioral: Write STAR story #6 (mentoring others)
- [ ] System Design: Instagram Feed - Part 2 (ranking, caching)

#### Friday (Day 25)
**Complex Heaps + Lab**
- [ ] #621 Task Scheduler (M) - 35 min
- [ ] #355 Design Twitter (M) - 40 min
- [ ] #295 Find Median from Data Stream (H) - 45 min

**Practical Lab**
```python
# Build: Event-Driven Feed System
- Implement CQRS pattern
- Kafka for event streaming
- Materialized views for feeds
- Handle celebrity problem
- Monitor with Prometheus
```

**Week 5 Deliverables:**
✅ 22 problems solved (trees/tries/heaps)
✅ Instagram Feed design document
✅ Event-driven architecture working
✅ Database replication tested

---

### 🗓 Week 6: Backtracking & Review
**Goal: Systematic approach to backtracking**

#### Monday (Day 26)
**Subsets Pattern**
- [ ] #78 Subsets (M) - 30 min
- [ ] #90 Subsets II (M) - 30 min
- [ ] #77 Combinations (M) - 30 min
- [ ] #216 Combination Sum III (M) - 30 min

**System Design**
- [ ] Review all designs so far
- [ ] Identify common patterns

#### Tuesday (Day 27)
**Permutations Pattern**
- [ ] #46 Permutations (M) - 30 min
- [ ] #47 Permutations II (M) - 35 min
- [ ] #31 Next Permutation (M) - 30 min ⚠️ (High-value!)
- [ ] **NEW**: #60 Permutation Sequence (H) - 40 min

#### Wednesday (Day 28)
**Combination Patterns**
- [ ] #39 Combination Sum (M) - 30 min
- [ ] #40 Combination Sum II (M) - 35 min
- [ ] #17 Letter Combinations (M) - 30 min
- [ ] #22 Generate Parentheses (M) - 30 min

**System Design**
- [ ] Design Twitter - Complete walkthrough
- [ ] Focus: Timeline, trending, search

#### Thursday (Day 29)
**Board Problems**
- [ ] #79 Word Search (M) - 35 min
- [ ] #131 Palindrome Partitioning (M) - 35 min
- [ ] #51 N-Queens (H) - 45 min
- [ ] #52 N-Queens II (H) - 30 min

**Evening**
- [ ] Behavioral: Write STAR story #7 (handling ambiguity)
- [ ] Mock behavioral interview with friend

#### Friday (Day 30)
**Review + Lab**
- [ ] Redo 5 hardest problems from Weeks 1-5
- [ ] Time yourself strictly

**Practical Lab**
```python
# Build: API Gateway with Circuit Breaker
- Route to multiple services
- Implement circuit breaker pattern
- Rate limiting per client
- Request/response transformation
- Health checks and auto-recovery
```

**Week 6 Assessment:**
- [ ] Mock coding interview (2 problems, 45 mins)
- [ ] Mock system design (45 mins)
- [ ] Review all behavioral stories

**Phase 1 Complete! 🎉**
- **Problems Solved**: 120+ (on track!)
- **System Designs**: 6 complete
- **Practical Projects**: 6 production-ready
- **Behavioral Stories**: 7 documented

---

## 📅 PHASE 2: ADVANCED PATTERNS (Weeks 7-12)
*Master complex algorithms, scale systems*

### 🗓 Week 7: Graphs Introduction
**Goal: Graph traversals without hesitation**

#### Monday (Day 31)
**Graph Basics - DFS**
- [ ] #200 Number of Islands (M) - 30 min
- [ ] #695 Max Area of Island (M) - 30 min
- [ ] #463 Island Perimeter (E) - 25 min
- [ ] #733 Flood Fill (E) - 20 min

**System Design**
- [ ] Design Uber - Part 1 (matching, location tracking)
- [ ] Geospatial indexing (QuadTree vs H3)

#### Tuesday (Day 32)
**Graph BFS**
- [ ] #994 Rotting Oranges (M) - 30 min
- [ ] #286 Walls and Gates (M) - 35 min
- [ ] #133 Clone Graph (M) - 30 min
- [ ] #417 Pacific Atlantic Water (M) - 40 min

**Practical**
- [ ] Implement QuadTree for location queries
- [ ] Benchmark range queries

#### Wednesday (Day 33)
**Advanced Graph Traversal**
- [ ] #130 Surrounded Regions (M) - 35 min
- [ ] #1091 Shortest Path Binary Matrix (M) - 35 min
- [ ] **NEW**: #785 Is Graph Bipartite? (M) - 35 min
- [ ] **NEW**: #399 Evaluate Division (M) - 40 min

**System Design**
- [ ] Design Uber - Part 2 (surge pricing, ETAs)
- [ ] Driver allocation algorithms

#### Thursday (Day 34)
**Topological Sort**
- [ ] #207 Course Schedule (M) - 35 min
- [ ] #210 Course Schedule II (M) - 35 min
- [ ] #269 Alien Dictionary (H) - 45 min ⚠️ (Critical!)
- [ ] #444 Sequence Reconstruction (M) - 40 min

**Evening**
- [ ] Behavioral: Write STAR story #8 (customer obsession)
- [ ] Practice whiteboarding a graph problem

#### Friday (Day 35)
**Union Find + Lab**
- [ ] #684 Redundant Connection (M) - 35 min
- [ ] #323 Number of Connected Components (M) - 30 min
- [ ] #261 Graph Valid Tree (M) - 35 min
- [ ] #305 Number of Islands II (H) - 45 min

**Practical Lab**
```python
# Build: Location Service with H3
- H3 hexagonal indexing
- Real-time driver tracking
- Efficient range queries
- WebSocket updates
- Scale to 1M drivers
```

**Week 7 Deliverables:**
✅ 20 problems solved (graph patterns)
✅ Uber design with geospatial
✅ Location service operational
✅ 8 behavioral stories ready

---

### 🗓 Week 8: Advanced Graphs & Shortest Paths
**Goal: Dijkstra/Bellman-Ford mastery**

#### Monday (Day 36)
**Shortest Path Algorithms**
- [ ] #743 Network Delay Time (M) - 35 min
- [ ] #787 Cheapest Flights K Stops (M) - 40 min
- [ ] #1514 Path with Max Probability (M) - 35 min
- [ ] **NEW**: #815 Bus Routes (H) - 45 min

**System Design**
- [ ] Design YouTube - Part 1 (upload, storage)
- [ ] Video encoding pipeline

#### Tuesday (Day 37)
**More Graph Algorithms**
- [ ] #127 Word Ladder (H) - 45 min
- [ ] #126 Word Ladder II (H) - 50 min
- [ ] #332 Reconstruct Itinerary (H) - 45 min
- [ ] **NEW**: #1192 Critical Connections (H) - 45 min

**Practical**
- [ ] Set up video transcoding pipeline
- [ ] FFmpeg + job queue

#### Wednesday (Day 38)
**Minimum Spanning Tree**
- [ ] #1584 Min Cost Connect All Points (M) - 40 min
- [ ] #1135 Connecting Cities Min Cost (M) - 35 min
- [ ] #1168 Optimize Water Distribution (H) - 45 min
- [ ] **NEW**: #1489 Critical Edges MST (H) - 45 min

**System Design**
- [ ] Design YouTube - Part 2 (CDN, streaming)
- [ ] Adaptive bitrate streaming

#### Thursday (Day 39)
**1-D Dynamic Programming Start**
- [ ] #70 Climbing Stairs (E) - 15 min
- [ ] #746 Min Cost Climbing Stairs (E) - 20 min
- [ ] #198 House Robber (M) - 30 min
- [ ] #213 House Robber II (M) - 35 min

**Evening**
- [ ] Behavioral: Write STAR story #9 (taking ownership)
- [ ] System Design: YouTube recommendations

#### Friday (Day 40)
**More 1-D DP + Lab**
- [ ] #5 Longest Palindromic Substring (M) - 35 min
- [ ] #647 Palindromic Substrings (M) - 30 min
- [ ] #91 Decode Ways (M) - 35 min
- [ ] #322 Coin Change (M) - 30 min

**Practical Lab**
```python
# Build: CDN Cache Simulator
- LFU cache implementation
- Geographic distribution
- Cache invalidation strategies
- Hit rate optimization
- Cost analysis dashboard
```

**Week 8 Deliverables:**
✅ 22 problems solved (graphs/DP start)
✅ YouTube design complete
✅ CDN simulator working
✅ Video pipeline tested

---

### 🗓 Week 9: Dynamic Programming Mastery
**Goal: DP clicks naturally**

#### Monday (Day 41)
**1-D DP Continued**
- [ ] #152 Maximum Product Subarray (M) - 35 min
- [ ] #139 Word Break (M) - 35 min
- [ ] #300 Longest Increasing Subsequence (M) - 35 min
- [ ] #416 Partition Equal Subset Sum (M) - 35 min

**System Design**
- [ ] Design Dropbox - Part 1 (sync protocol)
- [ ] Block-level deduplication

#### Tuesday (Day 42)
**Advanced 1-D DP**
- [ ] #673 Number of LIS (M) - 40 min
- [ ] #1143 Longest Common Subsequence (M) - 35 min
- [ ] **NEW**: #1235 Max Profit Job Scheduling (H) - 45 min ⚠️
- [ ] **NEW**: #1335 Min Difficulty Job Schedule (H) - 45 min

**Practical**
- [ ] Implement Merkle tree for file sync
- [ ] Handle conflicts

#### Wednesday (Day 43)
**2-D DP Introduction**
- [ ] #62 Unique Paths (M) - 25 min
- [ ] #63 Unique Paths II (M) - 30 min
- [ ] #64 Minimum Path Sum (M) - 30 min
- [ ] #221 Maximal Square (M) - 35 min

**System Design**
- [ ] Design Dropbox - Part 2 (versioning, sharing)
- [ ] Conflict resolution strategies

#### Thursday (Day 44)
**Classic 2-D DP**
- [ ] #72 Edit Distance (M) - 40 min
- [ ] #97 Interleaving String (M) - 40 min
- [ ] #115 Distinct Subsequences (H) - 45 min
- [ ] #10 Regular Expression Matching (H) - 45 min

**Evening**
- [ ] Behavioral: Write STAR story #10 (bias for action)
- [ ] Practice DP explanation techniques

#### Friday (Day 45)
**Complex DP + Lab**
- [ ] #309 Best Time Buy/Sell Cooldown (M) - 40 min
- [ ] #312 Burst Balloons (H) - 50 min
- [ ] #329 Longest Increasing Path Matrix (H) - 45 min
- [ ] **NEW**: #1406 Stone Game III (H) - 45 min

**Practical Lab**
```python
# Build: Distributed Transaction System
- Implement 2PC protocol
- Saga pattern for long transactions
- Compensation logic
- Idempotency keys
- Transaction monitoring
```

**Week 9 Deliverables:**
✅ 20 problems solved (DP mastery!)
✅ Dropbox sync design complete
✅ Transaction system working
✅ 10 behavioral stories

---

### 🗓 Week 10: Intervals & Greedy
**Goal: Optimal solutions intuitively**

#### Monday (Day 46)
**Interval Basics**
- [ ] #252 Meeting Rooms (E) - 20 min
- [ ] #56 Merge Intervals (M) - 30 min
- [ ] #57 Insert Interval (M) - 30 min
- [ ] #435 Non-overlapping Intervals (M) - 35 min

**System Design**
- [ ] Design Payment System - Part 1
- [ ] Idempotency design patterns

#### Tuesday (Day 47)
**Advanced Intervals**
- [ ] #253 Meeting Rooms II (M) - 35 min
- [ ] #1851 Minimum Interval Query (H) - 45 min
- [ ] #352 Data Stream as Disjoint Intervals (H) - 45 min
- [ ] #759 Employee Free Time (H) - 40 min

**Practical**
- [ ] Implement idempotent payment API
- [ ] Handle double-spend prevention

#### Wednesday (Day 48)
**Greedy Algorithms**
- [ ] #53 Maximum Subarray (M) - 25 min
- [ ] #55 Jump Game (M) - 30 min
- [ ] #45 Jump Game II (M) - 35 min
- [ ] #134 Gas Station (M) - 35 min

**System Design**
- [ ] Design Payment System - Part 2
- [ ] Fraud detection, reconciliation

#### Thursday (Day 49)
**More Greedy**
- [ ] #678 Valid Parenthesis String (M) - 35 min
- [ ] #763 Partition Labels (M) - 35 min
- [ ] #1899 Merge Triplets (M) - 35 min
- [ ] **NEW**: #1647 Min Deletions Unique Freq (M) - 35 min

**Evening**
- [ ] Behavioral: Write STAR story #11 (data-driven decision)
- [ ] Mock system design interview

#### Friday (Day 50)
**Math & Bit Manipulation**
- [ ] #136 Single Number (E) - 15 min
- [ ] #191 Number of 1 Bits (E) - 15 min
- [ ] #338 Counting Bits (E) - 25 min
- [ ] #371 Sum of Two Integers (M) - 30 min

**Practical Lab**
```python
# Build: Fraud Detection System
- Real-time transaction scoring
- ML model integration (simple)
- Rule engine
- Alert system
- False positive analysis
```

**Week 10 Deliverables:**
✅ 20 problems solved (intervals/greedy)
✅ Payment system design
✅ Fraud detection operational
✅ 11 behavioral stories

---

### 🗓 Week 11: Math, Geometry & Design
**Goal: Handle variety confidently**

#### Monday (Day 51)
**Math Problems**
- [ ] #202 Happy Number (E) - 20 min
- [ ] #66 Plus One (E) - 15 min
- [ ] #50 Pow(x, n) (M) - 30 min
- [ ] #43 Multiply Strings (M) - 35 min

**System Design**
- [ ] Design Netflix - Part 1
- [ ] Video catalog, search

#### Tuesday (Day 52)
**Geometry & Matrix**
- [ ] #48 Rotate Image (M) - 30 min
- [ ] #54 Spiral Matrix (M) - 35 min
- [ ] #73 Set Matrix Zeroes (M) - 30 min
- [ ] **NEW**: #149 Max Points on Line (H) - 45 min

**Practical**
- [ ] Implement video metadata service
- [ ] Elasticsearch for search

#### Wednesday (Day 53)
**String Manipulation**
- [ ] **NEW**: #68 Text Justification (H) - 45 min ⚠️
- [ ] **NEW**: #273 Integer to English Words (H) - 40 min ⚠️
- [ ] #6 Zigzag Conversion (M) - 30 min
- [ ] #12 Integer to Roman (M) - 30 min

**System Design**
- [ ] Design Netflix - Part 2
- [ ] Recommendation engine basics

#### Thursday (Day 54)
**Design Problems**
- [ ] **NEW**: #528 Random Pick with Weight (M) - 35 min ⚠️
- [ ] **NEW**: #535 Encode/Decode TinyURL (M) - 30 min
- [ ] **NEW**: #460 LFU Cache (H) - 45 min
- [ ] **NEW**: #1268 Search Suggestions System (M) - 35 min

**Evening**
- [ ] Behavioral: Write STAR story #12 (learn and be curious)
- [ ] Practice design problem explanations

#### Friday (Day 55)
**Complex Problems + Lab**
- [ ] **NEW**: #227 Basic Calculator II (M) - 40 min
- [ ] **NEW**: #772 Basic Calculator III (H) - 50 min
- [ ] #282 Expression Add Operators (H) - 50 min

**Practical Lab**
```python
# Build: Recommendation Service
- Collaborative filtering (basic)
- Content-based filtering
- A/B testing framework
- Real-time updates
- Performance metrics
```

**Week 11 Deliverables:**
✅ 20 problems solved (math/design)
✅ Netflix design complete
✅ Recommendation engine working
✅ String manipulation mastery

---

### 🗓 Week 12: Final Push & Integration
**Goal: Peak problem-solving speed**

#### Monday (Day 56)
**Company-Specific Problems**
Based on your target companies, pick from:
- [ ] Google: #843 Guess the Word (H)
- [ ] Meta: #1650 Lowest Common Ancestor III (M)
- [ ] Amazon: #1167 Min Cost Connect Sticks (M)
- [ ] Microsoft: #445 Add Two Numbers II (M)

**System Design**
- [ ] Design WhatsApp - Complete
- [ ] E2E encryption, delivery guarantees

#### Tuesday (Day 57)
**More Company Problems**
- [ ] Meta: #1249 Min Remove Valid Parentheses (M)
- [ ] Amazon: #1152 Analyze User Website Pattern (H)
- [ ] Google: #1153 String Transforms (H)
- [ ] Microsoft: #2344 Min Deletions Divisible (H)

**Practical**
- [ ] Implement end-to-end encryption
- [ ] Key exchange protocol

#### Wednesday (Day 58)
**Mixed Review Day**
- [ ] Redo 5 problems you struggled with most
- [ ] Focus on optimal solutions
- [ ] Time strictly: Easy 15min, Medium 25min, Hard 40min

**System Design**
- [ ] Design Discord
- [ ] Voice + text channels

#### Thursday (Day 59)
**Mock Interview Day**
- [ ] Morning: 2 coding problems (45 min)
- [ ] Afternoon: System design (45 min)
- [ ] Evening: Behavioral round (45 min)

#### Friday (Day 60)
**Final Lab + Review**
**Practical Lab**
```python
# Build: Complete Observability Stack
- Distributed tracing (OpenTelemetry)
- Metrics (Prometheus/Grafana)
- Logs (ELK stack)
- Alerts (PagerDuty integration)
- SLO/SLI dashboards
```

**Weekend Review**
- [ ] Portfolio project polish
- [ ] Update resume with projects
- [ ] Plan Phase 3

**Phase 2 Complete! 🎉**
- **Total Problems**: 180+ solved
- **System Designs**: 12 complete
- **Practical Projects**: 12 production-ready
- **Behavioral Stories**: 12 documented

---

## 📅 PHASE 3: INTERVIEW EXCELLENCE (Weeks 13-18)
*Polish, speed, and confidence*

### 🗓 Weeks 13-14: Advanced Patterns & Speed
**Goal: Any medium in 20 minutes**

#### Week 13 Focus
**Daily Pattern Mastery (2 hours)**
- Monday: Arrays/Hashing speed run (10 problems in 2 hours)
- Tuesday: Two Pointers/Sliding Window (8 problems)
- Wednesday: Trees/Graphs (8 problems)
- Thursday: DP review (6 problems)
- Friday: Mixed hard problems (4 problems)

**System Design Polish**
- Redesign 3 systems with different constraints
- Focus on trade-offs documentation
- Create comparison matrix

**New Additions**
- [ ] Concurrency problems (if targeting senior roles):
  - #1114 Print in Order (E)
  - #1115 Print FooBar Alternately (M)
  - #1195 Fizz Buzz Multithreaded (M)

#### Week 14 Focus
**Company-Specific Sprint**
- Research last 6 months of interview questions
- Solve 5 problems/day from target companies
- Mock interviews with company-specific questions

**Advanced Topics**
- [ ] DesignGurus: Microservices Patterns deep dive
- [ ] API Gateway, Service Mesh, Saga patterns
- [ ] Event sourcing, CQRS implementation

**Practical Project**
```python
# Build: Full Microservices Architecture
- 5+ services communicating
- Service discovery
- Distributed tracing
- Circuit breakers
- Complete monitoring
```

---

### 🗓 Weeks 15-16: System Design Mastery
**Goal: Handle any system design question**

#### Week 15: Complex Systems
**Daily Design Practice**
- Monday: Design TikTok (video + ML recommendations)
- Tuesday: Design Airbnb (search, booking, payments)
- Wednesday: Design Google Maps (routing, real-time traffic)
- Thursday: Design Zoom (WebRTC, scaling challenges)
- Friday: Design Amazon (catalog, cart, checkout, recommendations)

**DesignGurus Advanced**
- [ ] Complete Advanced System Design course
- [ ] Study Dynamo, Cassandra, Kafka internals
- [ ] CAP theorem deep dive
- [ ] Consensus algorithms (Raft, Paxos basics)

#### Week 16: Polish & Integration
**Mock Interview Marathon**
- 2 coding mocks daily
- 1 system design mock daily
- 1 behavioral mock daily
- Get feedback, iterate

**Final Practical Project**
```python
# Portfolio Showcase: Complete Platform
- All previous components integrated
- Production-ready documentation
- Performance benchmarks
- Cost analysis
- Deployment guide
```

---

### 🗓 Weeks 17-18: Behavioral Excellence
**Goal: Compelling storytelling**

#### Week 17: Story Development
**STAR Story Bank (15+ stories)**
Complete stories for:
- Leadership without authority
- Biggest technical challenge
- Conflict resolution (2 examples)
- Failed project (learning focus)
- Innovation/creativity
- Mentoring others
- Handling ambiguity
- Customer obsession
- Taking ownership
- Bias for action
- Data-driven decisions
- Learn and be curious
- Deliver results
- Dive deep
- Earn trust

**Practice Delivery**
- Record yourself daily
- Get feedback from peers
- Refine for clarity and impact

#### Week 18: Final Polish
**Reverse Interview Prep**
Prepare thoughtful questions about:
- Team structure and dynamics
- Technical challenges
- Growth opportunities
- Company culture
- Success metrics

**Logistics**
- Research each company deeply
- Prepare company-specific stories
- Plan interview attire
- Test video setup
- Prepare backup plans

---

## 📅 PHASE 4: ACTIVE INTERVIEWING (Weeks 19-24)
*Execute with confidence*

### 🗓 Weeks 19-20: Application Sprint
**Strategic Application**
- Apply to 3-5 companies per week
- Stagger by difficulty (warm-up → dream companies)
- Track in spreadsheet

**Daily Routine**
- Morning: 2 problems (maintenance)
- Evening: 1 system design review
- Continuous: Behavioral practice

### 🗓 Weeks 21-22: Phone Screens
**Preparation**
- Company-specific research
- Recent interview questions review
- Mock phone screens

**Execution**
- Schedule strategically
- Post-interview notes
- Iterate based on feedback

### 🗓 Weeks 23-24: Onsites
**Week 23: Final Preparation**
- Light problem practice (confidence builders)
- Review all system designs
- Polish behavioral stories
- Mental preparation

**Week 24: Interview Week**
- Trust your preparation
- Stay calm and confident
- Take notes after each round
- Send thank you notes

---

## 📊 Success Metrics & Milestones

### Phase Checkpoints

#### End of Phase 1 (Week 6)
- [ ] 120 problems solved
- [ ] Solve medium in 30 min consistently
- [ ] 6 system designs documented
- [ ] Portfolio 30% complete

#### End of Phase 2 (Week 12)  
- [ ] 180 problems solved
- [ ] Solve medium in 25 min consistently
- [ ] 12 system designs mastered
- [ ] Portfolio 70% complete

#### End of Phase 3 (Week 18)
- [ ] 200+ problems solved
- [ ] Solve medium in 20 min consistently
- [ ] 18+ system designs practiced
- [ ] Portfolio production-ready
- [ ] 15 behavioral stories polished

#### End of Phase 4 (Week 24)
- [ ] Multiple offers received
- [ ] Negotiation phase entered
- [ ] Dream company opportunity secured

---

## 🚀 Daily Execution Framework

### Standard Day Template
```yaml
Morning Session (90-120 min):
  6:00 - 6:15: Review yesterday + plan today
  6:15 - 7:15: Coding problems (2-3)
  7:15 - 7:45: System design reading/practice
  7:45 - 8:00: Update progress tracker

Evening Session (90-120 min):
  8:00 - 8:45: Practical lab/project work
  8:45 - 9:15: Additional coding or SD
  9:15 - 9:30: Behavioral story work
  9:30 - 10:00: Review and plan tomorrow
```

### Weekly Rhythm
- **Mon-Thu**: Core learning
- **Fri**: Practical labs + integration
- **Sat**: Mock interviews + weak areas
- **Sun**: Light review + project work

---

## 💪 Motivation & Mental Health

### Weekly Check-ins
Ask yourself:
1. What pattern clicked this week?
2. What am I still struggling with?
3. Am I maintaining work-life balance?
4. Do I need to adjust the pace?

### Burnout Prevention
- Take one full day off every 2 weeks
- Exercise daily (even 20 min walks)
- Maintain social connections
- Celebrate small wins
- Remember: Progress > Perfection

### Support System
- Find an accountability partner
- Join online communities (Blind, Discord)
- Share progress publicly (Twitter/LinkedIn)
- Get professional coaching if needed

---

## 📚 Resource Library

### Primary Resources
- **NeetCode Pro**: Video solutions for all problems
- **DesignGurus**: All courses, especially Grokking series
- **LeetCode Premium**: Company-specific questions (optional)

### Supplementary
- **Books**: DDIA, System Design Interview (Alex Xu)
- **YouTube**: NeetCode, ByteByteGo, System Design Interview
- **Blogs**: High Scalability, Engineering blogs (Uber, Airbnb, etc.)

### Tools
- **Coding**: VS Code with LeetCode extension
- **System Design**: Draw.io, Excalidraw
- **Mock Interviews**: Pramp, Interviewing.io
- **Progress Tracking**: Notion, Google Sheets

---

## 🎯 Final Tips

1. **Quality > Quantity**: Understanding 150 problems deeply beats solving 500 superficially
2. **Pattern Recognition**: Every new problem is a variation of patterns you know
3. **Explain Out Loud**: Practice verbalizing your thought process
4. **Time Management**: Stick to time limits religiously
5. **Stay Current**: Check LeetCode Discuss weekly for new patterns
6. **Trust the Process**: The plan works if you work the plan

---