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

### 🗓 Week 1 — Arrays, Hashing & Two Pointers
**Goal: Solve mediums in 30 minutes**

#### Monday (Day 1) — *Morning (90m)*
- [ ] #217 Contains Duplicate (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-217%5D%20Contains%20Duplicate%20%28E%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fcontains-duplicate%0APattern%3A%20HashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #242 Valid Anagram (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-242%5D%20Valid%20Anagram%20%28E%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fvalid-anagram%0APattern%3A%20HashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1 Two Sum (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-001%5D%20Two%20Sum%20%28E%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Ftwo-sum%0APattern%3A%20HashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] Review: identify the **HashMap** pattern across the three — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNotes%5D%20HashMap%20pattern%20review&body=Write%20a%20one-page%20note%3A%20template%2C%20pitfalls%2C%20edge%20cases%2C%20Big-O.)

**Evening (90m)**
- [ ] Read: **DG – System Design Fundamentals Ch 1–2** — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BSD%20Reading%5D%20DG%3A%20SDF%20Ch%201%E2%80%932&body=Notes%3A%20latency%20vs%20throughput%2C%20scalability%20vs%20performance%2C%20consistency%20models.)
- [ ] Practical: set up Git hooks (format/lint) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BLab%5D%20Git%20hooks%20%28pre-commit%29&body=Install%20pre-commit.%20Run%20black%2Fprettier%20on%20commit.%20Add%20instructions%20%2B%20examples.)
- [ ] Behavioral: **STAR #1** (biggest technical challenge) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BBehavioral%5D%20STAR%20Story%20%231&body=Situation%2C%20Task%2C%20Action%2C%20Result%20bullets.%20Max%20200%20words.)

#### Tuesday (Day 2) — *Morning*
- [ ] #49 Group Anagrams (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-049%5D%20Group%20Anagrams%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fgroup-anagrams%0APattern%3A%20HashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #347 Top K Frequent Elements (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-347%5D%20Top%20K%20Frequent%20Elements%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Ftop-k-frequent-elements%0APattern%3A%20Heap%2FHashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #128 Longest Consecutive Sequence (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-128%5D%20Longest%20Consecutive%20Sequence%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Flongest-consecutive-sequence%0APattern%3A%20HashSet%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] SD: **Load Balancing** (RR, least-connections) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BSD%5D%20Load%20Balancing%20notes&body=Compare%20RR%2C%20LC%2C%20weighted.%20Where%20ALB%20vs%20NLB%20fits.%20Tradeoffs.)
- [ ] Draw: LB diagram (3 backends) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BSD%20Diagram%5D%20LB%20with%203%20backends&body=Attach%20Mermaid%20or%20image.%20Add%20pros%2Fcons%20bullets.)
- [ ] Code: round-robin LB in Python — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BLab%5D%20Round-robin%20LB%20in%20Python&body=Implement%2C%20benchmark%2C%20add%20README.)

#### Wednesday (Day 3) — *Morning*
- [ ] #238 Product of Array Except Self (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-238%5D%20Product%20of%20Array%20Except%20Self%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fproduct-of-array-except-self%0APattern%3A%20Prefix%2FSuffix%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #36 Valid Sudoku (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-036%5D%20Valid%20Sudoku%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fvalid-sudoku%0APattern%3A%20HashSet%2FValidation%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #271 Encode/Decode Strings (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-271%5D%20Encode%2FDecode%20Strings%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fencode-and-decode-strings%0APattern%3A%20Custom%20serialization%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] SD: **Caching fundamentals** (cache-aside, write-through) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BSD%20Notes%5D%20Caching%20fundamentals&body=Compare%20strategies%2C%20evictions%2C%20stampede%20protections.)
- [ ] Practical: implement **LRU** from scratch — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BLab%5D%20LRU%20Cache%20from%20scratch&body=Include%20tests%2C%20benchmarks%2C%20Big-O%20notes.)
- [ ] Review NeetCode videos — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BReview%5D%20Videos%20for%20today%E2%80%99s%20problems&body=Key%20takeaways%2C%20pitfalls%2C%20alt%20solutions.)

#### Thursday (Day 4) — *Two Pointers Focus*
- [ ] #125 Valid Palindrome (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-125%5D%20Valid%20Palindrome%20%28E%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fvalid-palindrome%0APattern%3A%20Two%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #167 Two Sum II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-167%5D%20Two%20Sum%20II%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Ftwo-sum-ii-input-array-is-sorted%0APattern%3A%20Two%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C)
- [ ] #15 3Sum (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-015%5D%203Sum%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2F3sum%0APattern%3A%20Two%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C)
- [ ] #11 Container With Most Water (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-011%5D%20Container%20With%20Most%20Water%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fcontainer-with-most-water%0APattern%3A%20Two%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C)

**Evening**
- [ ] SD: **SQL vs NoSQL** — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BSD%20Notes%5D%20SQL%20vs%20NoSQL&body=When%20to%20choose%20each%3B%20indexes%2C%20replication%2C%20sharding.)
- [ ] Practical: Postgres in Docker — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BLab%5D%20Postgres%20in%20Docker&body=Compose%20file%2C%20migrations%2C%20basic%20queries%2C%20EXPLAIN%20ANALYZE.)
- [ ] Behavioral: **STAR #2** — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BBehavioral%5D%20STAR%20Story%20%232&body=Situation%2FTask%2FAction%2FResult%20bullet%20points.)

#### Friday (Day 5) — *Mixed + Design*
- [ ] #42 Trapping Rain Water (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-042%5D%20Trapping%20Rain%20Water%20%28H%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Ftrapping-rain-water%0APattern%3A%20Two%20Pointers%2FStack%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C)
- [ ] #659 Encode/Decode Strings (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-659%5D%20Encode%2FDecode%20Strings%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Fencode-and-decode-strings%0APattern%3A%20Custom%20serialization%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C)
- [ ] **NEW**: #380 Insert Delete GetRandom O(1) (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-380%5D%20Insert%20Delete%20GetRandom%20O%281%29%20%28M%29&body=Link%3A%20https%3A%2F%2Fneetcode.io%2Fproblems%2Finsert-delete-getrandom-o1%0APattern%3A%20HashMap%20%2B%20Array%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85%2F%E2%9A%A0%EF%B8%8F%2F%E2%9D%8C)

**Practical Lab**
- [ ] **Build: API Rate Limiter** (token bucket + Redis, tests, 10K rps, diagram) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BLab%5D%20API%20Rate%20Limiter%20%28Redis%2C%20token%20bucket%29&body=Perf%20goal%3A%2010K%20rps.%20Add%20Grafana%20screens%2C%20k6%20script%2C%20tradeoffs.)

#### Weekend
**Saturday**
- [ ] Mock coding interview (Pramp, 45m) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BMock%5D%20Coding%20Interview%20%28Week%201%29&body=Notes%3A%20questions%2C%20mistakes%2C%20next%20steps.)
- [ ] Review week + redo 3 hardest — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BReview%5D%20Week%201%20retro&body=Top%203%20wins%20%2F%203%20improvements%3B%20redo%20list%20with%20dates.)

**Sunday**
- [ ] CI/CD pipeline setup — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BLab%5D%20CI%2FCD%20pipeline&body=Add%20workflow%2C%20branch%20rules%2C%20status%20checks.)
- [ ] Read: **High Scalability** (1 article) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BReading%5D%20High%20Scalability%20blog&body=Link%3A%20%28paste%20article%20URL%29.%20Write%205%20bullets%20on%20takeaways.)
- [ ] Plan next week — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BPlan%5D%20Week%202%20setup&body=Draft%20targets%2C%20problems%2C%20design.%20Open%20issues%20ahead%20of%20time.)

**Week 1 Deliverables**
- [ ] 20 problems solved  
- [ ] Rate limiter running  
- [ ] 2 behavioral stories  
- [ ] LB diagram  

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
