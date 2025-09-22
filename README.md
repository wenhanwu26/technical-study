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

## 🗓 Week 2 — Sliding Window & Stack
**Goal: Recognize patterns within 5 minutes**

### Monday (Day 6) — Sliding Window Basics
- [ ] #121 Best Time to Buy/Sell Stock (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-121%5D%20Best%20Time%20to%20Buy/Sell%20Stock%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Sliding%20Window%20/%20Prefix%20Min%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #003 Longest Substring Without Repeating Characters (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-003%5D%20Longest%20Substring%20Without%20Repeating%20Characters%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Sliding%20Window%20%2B%20Set/Map%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #424 Longest Repeating Character Replacement (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-424%5D%20Longest%20Repeating%20Character%20Replacement%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Sliding%20Window%20%2B%20Count%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design Study**
- [ ] Design URL Shortener – Part 1 (requirements, capacity) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20URL%20Shortener%20%E2%80%93%20Part%201%20%28requirements%2C%20capacity%29&body=Capacity%20estimations%2C%20traffic%2C%20storage/day)
- [ ] Calculate storage needs for 100M URLs/day — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Calculate%20storage%20needs%20for%20100M%20URLs/day&body=Assumptions%2C%20key%20formulas%2C%20trade-offs)

### Tuesday (Day 7) — Advanced Sliding Window
- [ ] #567 Permutation in String (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-567%5D%20Permutation%20in%20String%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Sliding%20Window%20%2B%20Frequency%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #438 Find All Anagrams in a String (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-438%5D%20Find%20All%20Anagrams%20in%20a%20String%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Sliding%20Window%20%2B%20Frequency%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #076 Minimum Window Substring (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-076%5D%20Minimum%20Window%20Substring%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Sliding%20Window%20%2B%20Counter%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Implement consistent hashing in Python — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20consistent%20hashing%20in%20Python&body=Ring%20size%2C%20virtual%20nodes%3B%20include%20benchmarks)

### Wednesday (Day 8) — Stack Fundamentals
- [ ] #020 Valid Parentheses (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-020%5D%20Valid%20Parentheses%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Stack%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #155 Min Stack (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-155%5D%20Min%20Stack%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Two%20stacks%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #150 Evaluate Reverse Polish Notation (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-150%5D%20Evaluate%20Reverse%20Polish%20Notation%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Stack%20eval%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #022 Generate Parentheses (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-022%5D%20Generate%20Parentheses%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20/%20Stack%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design URL Shortener – Part 2 (API design, schema) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20URL%20Shortener%20%E2%80%93%20Part%202%20%28API%20design%2C%20schema%29&body=Endpoints%2C%20DB%20schema%2C%20indexes%2C%20rate%20limits)

### Thursday (Day 9) — Advanced Stack
- [ ] #739 Daily Temperatures (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-739%5D%20Daily%20Temperatures%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Monotonic%20Stack%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #853 Car Fleet (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-853%5D%20Car%20Fleet%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Stack%20/%20Sorting%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #084 Largest Rectangle in Histogram (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-084%5D%20Largest%20Rectangle%20in%20Histogram%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Monotonic%20Stack%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #224 Basic Calculator (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-224%5D%20Basic%20Calculator%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Stack%20/%20Parsing%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Deep dive: Caching strategies — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Deep%20dive%3A%20Caching%20strategies&body=Cache-aside%2C%20write-through%2C%20write-back%2C%20stampede%20protection)
- [ ] Behavioral: STAR #3 (leadership without authority) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%233%20%28leadership%20without%20authority%29&body=Write%20concise%20bullets)

### Friday (Day 10) — Design & Practical

```python
# Build: Distributed Cache
- LRU eviction policy
- Consistent hashing for distribution
- Handle cache stampede
- Benchmark vs Redis
- Grafana metrics dashboard
```

- [ ] Complete URL Shortener design (analytics, custom URLs) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Complete%20URL%20Shortener%20design%20%28analytics%2C%20custom%20URLs%29&body=Add%20analytics%20events%2C%20custom%20aliases%2C%20abuse%20prevention)
- [ ] #362 Design Hit Counter (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-362%5D%20Design%20Hit%20Counter%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Queue%20/%20Sliding%20Window%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Week 2 Deliverables**
- [ ] 18 problems solved
- [ ] URL Shortener design doc
- [ ] Distributed cache with monitoring
- [ ] 3 behavioral stories total


## 🗓 Week 3 — Binary Search & Linked Lists
**Goal: Handle pointer manipulation confidently**

### Monday (Day 11) — Binary Search Basics
- [ ] #704 Binary Search (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-704%5D%20Binary%20Search%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #074 Search a 2D Matrix (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-074%5D%20Search%20a%202D%20Matrix%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #875 Koko Eating Bananas (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-875%5D%20Koko%20Eating%20Bananas%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%20on%20Answer%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #153 Find Minimum in Rotated Array (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-153%5D%20Find%20Minimum%20in%20Rotated%20Array%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%20variants%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Read about Database Indexing (B-trees, LSM trees) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Read%20about%20Database%20Indexing%20%28B-trees%2C%20LSM%20trees%29&body=When%20to%20use%20each%3B%20write%20amplification%3B%20range%20vs%20write-heavy)

### Tuesday (Day 12) — Advanced Binary Search
- [ ] #033 Search in Rotated Sorted Array (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-033%5D%20Search%20in%20Rotated%20Sorted%20Array%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%20variants%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #981 Time Based Key-Value Store (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-981%5D%20Time%20Based%20Key-Value%20Store%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%20/%20Map%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #004 Median of Two Sorted Arrays (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-004%5D%20Median%20of%20Two%20Sorted%20Arrays%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%20partitions%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #410 Split Array Largest Sum (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-410%5D%20Split%20Array%20Largest%20Sum%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Binary%20Search%20on%20Answer%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] PostgreSQL: Create indexes & EXPLAIN ANALYZE — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=PostgreSQL%3A%20Create%20indexes%20%26%20EXPLAIN%20ANALYZE&body=Compare%20before/after%3B%20include%20screenshots)

### Wednesday (Day 13) — Linked List Fundamentals
- [ ] #206 Reverse Linked List (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-206%5D%20Reverse%20Linked%20List%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #021 Merge Two Sorted Lists (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-021%5D%20Merge%20Two%20Sorted%20Lists%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Pointers%20/%20Merge%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #141 Linked List Cycle (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-141%5D%20Linked%20List%20Cycle%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Floyd%27s%20Tortoise%20%26%20Hare%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #876 Middle of Linked List (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-876%5D%20Middle%20of%20Linked%20List%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Two%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Pastebin (requirements, API, storage calc) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Pastebin%20%28requirements%2C%20API%2C%20storage%20calc%29&body=Expiration%20strategy%2C%20abuse%20prevention)

### Thursday (Day 14) — Advanced Linked Lists
- [ ] #143 Reorder List (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-143%5D%20Reorder%20List%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Split%20%2B%20Reverse%20%2B%20Merge%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #019 Remove Nth Node from End of List (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-019%5D%20Remove%20Nth%20Node%20from%20End%20of%20List%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Two%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #138 Copy List with Random Pointer (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-138%5D%20Copy%20List%20with%20Random%20Pointer%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20HashMap%20or%20interleaving%20nodes%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #002 Add Two Numbers (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-002%5D%20Add%20Two%20Numbers%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Linked%20List%20%2B%20carry%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #4 (failed project learning) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%234%20%28failed%20project%20learning%29&body=What%20changed%20next%20time%3F)
- [ ] Review patterns of the week — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Review%20patterns%20of%20the%20week&body=Summarize%20pitfalls%20%26%20templates)

### Friday (Day 15) — Complex + Lab
- [ ] #023 Merge k Sorted Lists (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-023%5D%20Merge%20k%20Sorted%20Lists%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Heap%20/%20Divide%20%26%20Conquer%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #025 Reverse Nodes in k-Group (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-025%5D%20Reverse%20Nodes%20in%20k-Group%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Pointers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #146 LRU Cache (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-146%5D%20LRU%20Cache%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20HashMap%20%2B%20DLL%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Message Queue with WAL
- Implement pub/sub pattern
- Write-ahead logging for durability
- Handle consumer failures
- At-least-once delivery guarantee
- Load test with 100K messages
```


**Week 3 Deliverables**
- [ ] 22 problems solved
- [ ] Pastebin design complete
- [ ] Message queue with persistence
- [ ] DB indexing benchmarks


## 🗓 Week 4 — Trees Introduction
**Goal: Tree traversals become second nature**

### Monday (Day 16) — Tree Basics (DFS)
- [ ] #104 Maximum Depth of Binary Tree (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-104%5D%20Maximum%20Depth%20of%20Binary%20Tree%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #100 Same Tree (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-100%5D%20Same%20Tree%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #226 Invert Binary Tree (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-226%5D%20Invert%20Binary%20Tree%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS/BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #572 Subtree of Another Tree (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-572%5D%20Subtree%20of%20Another%20Tree%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Chat App – Part 1 (1-on-1) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Chat%20App%20%E2%80%93%20Part%201%20%281-on-1%29&body=Message%20delivery%2C%20online%20presence)

### Tuesday (Day 17) — Tree BFS & Views
- [ ] #102 Binary Tree Level Order Traversal (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-102%5D%20Binary%20Tree%20Level%20Order%20Traversal%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #199 Binary Tree Right Side View (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-199%5D%20Binary%20Tree%20Right%20Side%20View%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS/DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1448 Count Good Nodes in Binary Tree (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1448%5D%20Count%20Good%20Nodes%20in%20Binary%20Tree%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #103 Binary Tree Zigzag Level Order Traversal (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-103%5D%20Binary%20Tree%20Zigzag%20Level%20Order%20Traversal%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Implement WebSocket server for real-time chat — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20WebSocket%20server%20for%20real-time%20chat&body=Handle%20connect/disconnect%3B%20heartbeats)

### Wednesday (Day 18) — BST Ops
- [ ] #098 Validate Binary Search Tree (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-098%5D%20Validate%20Binary%20Search%20Tree%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%20/%20Bounds%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #230 Kth Smallest Element in a BST (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-230%5D%20Kth%20Smallest%20Element%20in%20a%20BST%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Inorder%20traversal%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #235 Lowest Common Ancestor of a BST (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-235%5D%20Lowest%20Common%20Ancestor%20of%20a%20BST%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BST%20properties%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #701 Insert into a Binary Search Tree (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-701%5D%20Insert%20into%20a%20Binary%20Search%20Tree%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BST%20insert%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Chat App – Part 2 (groups, receipts) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Chat%20App%20%E2%80%93%20Part%202%20%28groups%2C%20receipts%29&body=Ordering%20guarantees%2C%20idempotency)

### Thursday (Day 19) — Tree Construction
- [ ] #105 Construct Binary Tree from Preorder and Inorder Traversal (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-105%5D%20Construct%20Binary%20Tree%20from%20Preorder%20and%20Inorder%20Traversal%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Recursion%20%2B%20HashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #106 Construct Binary Tree from Inorder and Postorder Traversal (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-106%5D%20Construct%20Binary%20Tree%20from%20Inorder%20and%20Postorder%20Traversal%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Recursion%20%2B%20HashMap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #297 Serialize and Deserialize Binary Tree (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-297%5D%20Serialize%20and%20Deserialize%20Binary%20Tree%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20BFS/DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #863 All Nodes Distance K in Binary Tree (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-863%5D%20All%20Nodes%20Distance%20K%20in%20Binary%20Tree%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Graph%20from%20tree%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #5 (innovation/creativity) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%235%20%28innovation/creativity%29&body=Impact%20focus)
- [ ] Explain tree recursion out loud — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Explain%20tree%20recursion%20out%20loud&body=Record%20yourself%3B%205%E2%80%937%20min)

### Friday (Day 20) — Complex Trees + Lab
- [ ] #124 Binary Tree Maximum Path Sum (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-124%5D%20Binary%20Tree%20Maximum%20Path%20Sum%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20DFS%20%2B%20carry%20sums%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #543 Diameter of Binary Tree (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-543%5D%20Diameter%20of%20Binary%20Tree%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1110 Delete Nodes And Return Forest (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1110%5D%20Delete%20Nodes%20And%20Return%20Forest%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%20%2B%20set%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Real-time Notification Service
- WebSocket connections management
- Redis pub/sub for fan-out
- Delivery acknowledgments
- Retry with exponential backoff
- Scale to 10K concurrent connections
```


**Week 4 Deliverables**
- [ ] 20 problems solved
- [ ] Chat application design
- [ ] Notification service running
- [ ] 5 behavioral stories


## 🗓 Week 5 — Advanced Trees & Tries
**Goal: Complex tree problems in 30 mins**

### Monday (Day 21) — More Tree Patterns
- [ ] #110 Balanced Binary Tree (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-110%5D%20Balanced%20Binary%20Tree%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #951 Flip Equivalent Binary Trees (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-951%5D%20Flip%20Equivalent%20Binary%20Trees%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #236 Lowest Common Ancestor of a Binary Tree (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-236%5D%20Lowest%20Common%20Ancestor%20of%20a%20Binary%20Tree%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #428 Serialize and Deserialize N-ary Tree (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-428%5D%20Serialize%20and%20Deserialize%20N-ary%20Tree%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20BFS/DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Read: DB replication strategies — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Read%3A%20DB%20replication%20strategies&body=Master-slave%20vs%20multi-master%3B%20read%20replicas)

### Tuesday (Day 22) — Path Sum Family
- [ ] #112 Path Sum (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-112%5D%20Path%20Sum%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #113 Path Sum II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-113%5D%20Path%20Sum%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #437 Path Sum III (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-437%5D%20Path%20Sum%20III%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Prefix%20sum%20on%20tree%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #129 Sum Root to Leaf Numbers (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-129%5D%20Sum%20Root%20to%20Leaf%20Numbers%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Set up PostgreSQL replication — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Set%20up%20PostgreSQL%20replication&body=Primary/replica%3B%20failover%20drill)

### Wednesday (Day 23) — Tries Intro
- [ ] #208 Implement Trie (Prefix Tree) (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-208%5D%20Implement%20Trie%20%28Prefix%20Tree%29%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Trie%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #211 Design Add and Search Words Data Structure (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-211%5D%20Design%20Add%20and%20Search%20Words%20Data%20Structure%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Trie%20%2B%20wildcard%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #212 Word Search II (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-212%5D%20Word%20Search%20II%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Trie%20%2B%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #588 Design In-Memory File System (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-588%5D%20Design%20In-Memory%20File%20System%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Trie/Map%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Instagram Feed – Part 1 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Instagram%20Feed%20%E2%80%93%20Part%201&body=Timeline%20generation%20strategies)

### Thursday (Day 24) — Heaps
- [ ] #703 Kth Largest Element in a Stream (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-703%5D%20Kth%20Largest%20Element%20in%20a%20Stream%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Heap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1046 Last Stone Weight (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1046%5D%20Last%20Stone%20Weight%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Heap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #973 K Closest Points to Origin (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-973%5D%20K%20Closest%20Points%20to%20Origin%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Heap%20/%20Sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #215 Kth Largest Element in an Array (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-215%5D%20Kth%20Largest%20Element%20in%20an%20Array%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Heap%20/%20Quickselect%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #6 (mentoring) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%236%20%28mentoring%29&body=Specific%20outcomes)
- [ ] Instagram Feed – Part 2 (ranking, caching) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Instagram%20Feed%20%E2%80%93%20Part%202%20%28ranking%2C%20caching%29&body=Hot%20vs%20cold%20feed%3B%20precompute)

### Friday (Day 25) — Complex Heaps + Lab
- [ ] #621 Task Scheduler (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-621%5D%20Task%20Scheduler%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20%2B%20Heap%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #355 Design Twitter (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-355%5D%20Design%20Twitter%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Heap%20%2B%20Map%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #295 Find Median from Data Stream (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-295%5D%20Find%20Median%20from%20Data%20Stream%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Two%20heaps%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Event-Driven Feed System
- Implement CQRS pattern
- Kafka for event streaming
- Materialized views for feeds
- Handle celebrity problem
- Monitor with Prometheus
```


**Week 5 Deliverables**
- [ ] 22 problems solved
- [ ] Instagram Feed design doc
- [ ] Event-driven architecture working
- [ ] DB replication tested


## 🗓 Week 6 — Backtracking & Review
**Goal: Systematic approach to backtracking**

### Monday (Day 26) — Subsets Pattern
- [ ] #078 Subsets (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-078%5D%20Subsets%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #090 Subsets II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-090%5D%20Subsets%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20de-dup%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #077 Combinations (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-077%5D%20Combinations%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #216 Combination Sum III (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-216%5D%20Combination%20Sum%20III%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Review all designs so far — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Review%20all%20designs%20so%20far&body=Identify%20bottlenecks%3B%20scaling%20options)

### Tuesday (Day 27) — Permutations
- [ ] #046 Permutations (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-046%5D%20Permutations%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #047 Permutations II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-047%5D%20Permutations%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20de-dup%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #031 Next Permutation (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-031%5D%20Next%20Permutation%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20/%20Arrays%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #060 Permutation Sequence (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-060%5D%20Permutation%20Sequence%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Math%20/%20Factoradic%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

### Wednesday (Day 28) — Combinations
- [ ] #039 Combination Sum (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-039%5D%20Combination%20Sum%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #040 Combination Sum II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-040%5D%20Combination%20Sum%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20de-dup%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #017 Letter Combinations of a Phone Number (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-017%5D%20Letter%20Combinations%20of%20a%20Phone%20Number%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #022 Generate Parentheses (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-022%5D%20Generate%20Parentheses%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Twitter – Complete walkthrough — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Twitter%20%E2%80%93%20Complete%20walkthrough&body=Timeline%2C%20trends%2C%20search)

### Thursday (Day 29) — Boards
- [ ] #079 Word Search (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-079%5D%20Word%20Search%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #131 Palindrome Partitioning (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-131%5D%20Palindrome%20Partitioning%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #051 N-Queens (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-051%5D%20N-Queens%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20bitmasks%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #052 N-Queens II (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-052%5D%20N-Queens%20II%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20bitmasks%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #7 (handling ambiguity) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%237%20%28handling%20ambiguity%29&body=Clarify%20risks%2C%20unknowns)
- [ ] Mock behavioral interview — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Mock%20behavioral%20interview&body=Feedback%20focus)

### Friday (Day 30) — Review + Lab
- [ ] Redo 5 hardest problems from Weeks 1–5 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Redo%205%20hardest%20problems%20from%20Weeks%201%E2%80%935&body=Timebox%20strictly%3B%20note%20new%20insights)

```python
# Build: API Gateway with Circuit Breaker
- Route to multiple services
- Implement circuit breaker pattern
- Rate limiting per client
- Request/response transformation
- Health checks and auto-recovery
```


**Week 6 Assessment**
- [ ] Mock coding interview (2 problems, 45m)
- [ ] Mock system design (45m)
- [ ] Review all behavioral stories


## 🗓 Week 7 — Graphs Introduction
**Goal: Graph traversals without hesitation**

### Monday (Day 31) — Graph Basics (DFS)
- [ ] #200 Number of Islands (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-200%5D%20Number%20of%20Islands%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #695 Max Area of Island (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-695%5D%20Max%20Area%20of%20Island%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #463 Island Perimeter (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-463%5D%20Island%20Perimeter%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS/Math%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #733 Flood Fill (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-733%5D%20Flood%20Fill%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DFS/BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Uber – Part 1 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Uber%20%E2%80%93%20Part%201&body=Matching%2C%20location%20tracking%3B%20geospatial%20index%20%28QuadTree%20vs%20H3%29)

### Tuesday (Day 32) — Graph BFS
- [ ] #994 Rotting Oranges (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-994%5D%20Rotting%20Oranges%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #286 Walls and Gates (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-286%5D%20Walls%20and%20Gates%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #133 Clone Graph (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-133%5D%20Clone%20Graph%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS/DFS%20%2B%20Map%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #417 Pacific Atlantic Water Flow (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-417%5D%20Pacific%20Atlantic%20Water%20Flow%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS/DFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Implement QuadTree for location queries — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20QuadTree%20for%20location%20queries&body=Benchmark%20range%20queries)

### Wednesday (Day 33) — Advanced Traversal
- [ ] #130 Surrounded Regions (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-130%5D%20Surrounded%20Regions%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DFS/BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1091 Shortest Path in Binary Matrix (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1091%5D%20Shortest%20Path%20in%20Binary%20Matrix%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #785 Is Graph Bipartite? (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-785%5D%20Is%20Graph%20Bipartite%3F%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20BFS/DFS%20%2B%20coloring%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #399 Evaluate Division (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-399%5D%20Evaluate%20Division%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Graph%20%2B%20DFS/BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Uber – Part 2 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Uber%20%E2%80%93%20Part%202&body=Surge%20pricing%2C%20ETAs%3B%20driver%20allocation)

### Thursday (Day 34) — Topological Sort
- [ ] #207 Course Schedule (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-207%5D%20Course%20Schedule%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Topo%20sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #210 Course Schedule II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-210%5D%20Course%20Schedule%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Topo%20sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #269 Alien Dictionary (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-269%5D%20Alien%20Dictionary%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Topo%20sort%20%2B%20ordering%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #444 Sequence Reconstruction (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-444%5D%20Sequence%20Reconstruction%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Topo%20sort%20%2B%20uniqueness%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #8 (customer obsession) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%238%20%28customer%20obsession%29&body=What%20changed%20for%20users%3F)
- [ ] Whiteboard a graph problem — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Whiteboard%20a%20graph%20problem&body=Record%2010-minute%20explanation)

### Friday (Day 35) — Union Find + Lab
- [ ] #684 Redundant Connection (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-684%5D%20Redundant%20Connection%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Union%20Find%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #323 Number of Connected Components in an Undirected Graph (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-323%5D%20Number%20of%20Connected%20Components%20in%20an%20Undirected%20Graph%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Union%20Find%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #261 Graph Valid Tree (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-261%5D%20Graph%20Valid%20Tree%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Union%20Find%20/%20BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #305 Number of Islands II (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-305%5D%20Number%20of%20Islands%20II%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Union%20Find%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Location Service with H3
- H3 hexagonal indexing
- Real-time driver tracking
- Efficient range queries
- WebSocket updates
- Scale to 1M drivers
```


**Week 7 Deliverables**
- [ ] 20 problems solved
- [ ] Uber design with geospatial
- [ ] Location service operational
- [ ] 8 behavioral stories


## 🗓 Week 8 — Advanced Graphs & Shortest Paths
**Goal: Dijkstra/Bellman-Ford mastery**

### Monday (Day 36) — Shortest Paths
- [ ] #743 Network Delay Time (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-743%5D%20Network%20Delay%20Time%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Dijkstra%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #787 Cheapest Flights Within K Stops (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-787%5D%20Cheapest%20Flights%20Within%20K%20Stops%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP/BFS%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1514 Path with Maximum Probability (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1514%5D%20Path%20with%20Maximum%20Probability%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Dijkstra%20%28max-heap%29%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #815 Bus Routes (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-815%5D%20Bus%20Routes%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20BFS%20on%20routes%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design YouTube – Part 1 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20YouTube%20%E2%80%93%20Part%201&body=Upload%2C%20storage%3B%20encoding%20pipeline)

### Tuesday (Day 37) — More Graph Algorithms
- [ ] #127 Word Ladder (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-127%5D%20Word%20Ladder%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20BFS%20%2B%20frontier%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #126 Word Ladder II (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-126%5D%20Word%20Ladder%20II%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20BFS%20%2B%20paths%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #332 Reconstruct Itinerary (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-332%5D%20Reconstruct%20Itinerary%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Hierholzer%20/%20Eulerian%20path%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1192 Critical Connections in a Network (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1192%5D%20Critical%20Connections%20in%20a%20Network%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Tarjan%20bridges%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Set up video transcoding pipeline — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Set%20up%20video%20transcoding%20pipeline&body=FFmpeg%20%2B%20job%20queue)

### Wednesday (Day 38) — Minimum Spanning Tree
- [ ] #1584 Min Cost to Connect All Points (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1584%5D%20Min%20Cost%20to%20Connect%20All%20Points%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Prim/Kruskal%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1135 Connecting Cities With Minimum Cost (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1135%5D%20Connecting%20Cities%20With%20Minimum%20Cost%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Kruskal%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1168 Optimize Water Distribution in a Village (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1168%5D%20Optimize%20Water%20Distribution%20in%20a%20Village%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20MST%20super%20node%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1489 Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1489%5D%20Find%20Critical%20and%20Pseudo-Critical%20Edges%20in%20Minimum%20Spanning%20Tree%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20MST%20%2B%20classification%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design YouTube – Part 2 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20YouTube%20%E2%80%93%20Part%202&body=CDN%2C%20streaming%3B%20ABR)

### Thursday (Day 39) — 1‑D DP Start
- [ ] #070 Climbing Stairs (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-070%5D%20Climbing%20Stairs%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #746 Min Cost Climbing Stairs (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-746%5D%20Min%20Cost%20Climbing%20Stairs%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #198 House Robber (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-198%5D%20House%20Robber%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #213 House Robber II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-213%5D%20House%20Robber%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%20%2B%20ring%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #9 (ownership) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%239%20%28ownership%29&body=Specific%20outcomes)
- [ ] YouTube: recommendations overview — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=YouTube%3A%20recommendations%20overview&body=Online/offline%2C%20candidate%20generation)

### Friday (Day 40) — More 1‑D DP + Lab
- [ ] #005 Longest Palindromic Substring (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-005%5D%20Longest%20Palindromic%20Substring%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Expand%20center%20/%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #647 Palindromic Substrings (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-647%5D%20Palindromic%20Substrings%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Expand%20center%20/%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #091 Decode Ways (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-091%5D%20Decode%20Ways%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #322 Coin Change (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-322%5D%20Coin%20Change%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: CDN Cache Simulator
- LFU cache implementation
- Geographic distribution
- Cache invalidation strategies
- Hit rate optimization
- Cost analysis dashboard
```


**Week 8 Deliverables**
- [ ] 22 problems solved
- [ ] YouTube design complete
- [ ] CDN simulator working
- [ ] Video pipeline tested


## 🗓 Week 9 — Dynamic Programming Mastery
**Goal: DP clicks naturally**

### Monday (Day 41) — 1‑D DP Continued
- [ ] #152 Maximum Product Subarray (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-152%5D%20Maximum%20Product%20Subarray%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%20/%20track%20min-max%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #139 Word Break (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-139%5D%20Word%20Break%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%20/%20Trie%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #300 Longest Increasing Subsequence (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-300%5D%20Longest%20Increasing%20Subsequence%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%20/%20binary%20search%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #416 Partition Equal Subset Sum (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-416%5D%20Partition%20Equal%20Subset%20Sum%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Knapsack%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Dropbox – Part 1 (sync protocol) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Dropbox%20%E2%80%93%20Part%201%20%28sync%20protocol%29&body=Block-level%20deduplication)

### Tuesday (Day 42) — Advanced 1‑D DP
- [ ] #673 Number of Longest Increasing Subsequence (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-673%5D%20Number%20of%20Longest%20Increasing%20Subsequence%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%20%2B%20counts%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1143 Longest Common Subsequence (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1143%5D%20Longest%20Common%20Subsequence%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1235 Maximum Profit in Job Scheduling (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1235%5D%20Maximum%20Profit%20in%20Job%20Scheduling%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20DP%20%2B%20binary%20search%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1335 Minimum Difficulty of a Job Schedule (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1335%5D%20Minimum%20Difficulty%20of%20a%20Job%20Schedule%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Implement Merkle tree for file sync — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20Merkle%20tree%20for%20file%20sync&body=Conflict%20handling)

### Wednesday (Day 43) — 2‑D DP Intro
- [ ] #062 Unique Paths (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-062%5D%20Unique%20Paths%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #063 Unique Paths II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-063%5D%20Unique%20Paths%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #064 Minimum Path Sum (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-064%5D%20Minimum%20Path%20Sum%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #221 Maximal Square (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-221%5D%20Maximal%20Square%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Dropbox – Part 2 (versioning, sharing) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Dropbox%20%E2%80%93%20Part%202%20%28versioning%2C%20sharing%29&body=Conflicts%2C%20permissions)

### Thursday (Day 44) — Classic 2‑D DP
- [ ] #072 Edit Distance (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-072%5D%20Edit%20Distance%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #097 Interleaving String (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-097%5D%20Interleaving%20String%20%28M%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #115 Distinct Subsequences (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-115%5D%20Distinct%20Subsequences%20%28H%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #010 Regular Expression Matching (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-010%5D%20Regular%20Expression%20Matching%20%28H%29&body=Problem%20URL%3A%0APattern%3A%202D%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #10 (bias for action) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%2310%20%28bias%20for%20action%29&body=Small%20bets)
- [ ] Practice DP explanations — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Practice%20DP%20explanations&body=5-minute%20whiteboards)

### Friday (Day 45) — Complex DP + Lab
- [ ] #309 Best Time to Buy and Sell Stock with Cooldown (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-309%5D%20Best%20Time%20to%20Buy%20and%20Sell%20Stock%20with%20Cooldown%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #312 Burst Balloons (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-312%5D%20Burst%20Balloons%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Interval%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #329 Longest Increasing Path in a Matrix (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-329%5D%20Longest%20Increasing%20Path%20in%20a%20Matrix%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20DFS%20%2B%20memo%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1406 Stone Game III (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1406%5D%20Stone%20Game%20III%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20DP%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Distributed Transaction System
- Implement 2PC protocol
- Saga pattern for long transactions
- Compensation logic
- Idempotency keys
- Transaction monitoring
```


**Week 9 Deliverables**
- [ ] 20 problems solved
- [ ] Dropbox design complete
- [ ] Transaction system working
- [ ] 10 behavioral stories


## 🗓 Week 10 — Intervals & Greedy
**Goal: Optimal solutions intuitively**

### Monday (Day 46) — Interval Basics
- [ ] #252 Meeting Rooms (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-252%5D%20Meeting%20Rooms%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Intervals%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #056 Merge Intervals (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-056%5D%20Merge%20Intervals%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Intervals%20%2B%20sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #057 Insert Interval (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-057%5D%20Insert%20Interval%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Intervals%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #435 Non-overlapping Intervals (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-435%5D%20Non-overlapping%20Intervals%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20%2B%20sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Payment System – Part 1 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Payment%20System%20%E2%80%93%20Part%201&body=Idempotency%20design%20patterns)

### Tuesday (Day 47) — Advanced Intervals
- [ ] #253 Meeting Rooms II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-253%5D%20Meeting%20Rooms%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Heap%20%2B%20intervals%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1851 Minimum Interval to Include Each Query (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1851%5D%20Minimum%20Interval%20to%20Include%20Each%20Query%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Heap%20%2B%20sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #352 Data Stream as Disjoint Intervals (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-352%5D%20Data%20Stream%20as%20Disjoint%20Intervals%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20TreeMap/ordered%20map%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #759 Employee Free Time (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-759%5D%20Employee%20Free%20Time%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Intervals%20%2B%20merge%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Implement idempotent payment API — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20idempotent%20payment%20API&body=Idempotency%20keys%3B%20retries)

### Wednesday (Day 48) — Greedy
- [ ] #053 Maximum Subarray (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-053%5D%20Maximum%20Subarray%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Kadane%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #055 Jump Game (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-055%5D%20Jump%20Game%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20reach%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #045 Jump Game II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-045%5D%20Jump%20Game%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20layers%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #134 Gas Station (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-134%5D%20Gas%20Station%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Payment System – Part 2 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Payment%20System%20%E2%80%93%20Part%202&body=Fraud%20detection%2C%20reconciliation)

### Thursday (Day 49) — More Greedy
- [ ] #678 Valid Parenthesis String (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-678%5D%20Valid%20Parenthesis%20String%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20bounds%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #763 Partition Labels (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-763%5D%20Partition%20Labels%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20partitions%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1899 Merge Triplets to Form Target Triplet (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1899%5D%20Merge%20Triplets%20to%20Form%20Target%20Triplet%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1647 Minimum Deletions to Make Character Frequencies Unique (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1647%5D%20Minimum%20Deletions%20to%20Make%20Character%20Frequencies%20Unique%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #11 (data-driven decision) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%2311%20%28data-driven%20decision%29&body=Metrics%2C%20before/after)
- [ ] Mock system design interview — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Mock%20system%20design%20interview&body=Timed%2045min)

### Friday (Day 50) — Math & Bits + Lab
- [ ] #136 Single Number (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-136%5D%20Single%20Number%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20XOR%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #191 Number of 1 Bits (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-191%5D%20Number%20of%201%20Bits%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Bit%20count%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #338 Counting Bits (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-338%5D%20Counting%20Bits%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20DP/bits%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #371 Sum of Two Integers (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-371%5D%20Sum%20of%20Two%20Integers%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Bitwise%20%2B%20carry%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Fraud Detection System
- Real-time transaction scoring
- Simple ML model + rule engine
- Alerts and triage
- False positive analysis
```


**Week 10 Deliverables**
- [ ] 20 problems solved
- [ ] Payment system design
- [ ] Fraud detection operational
- [ ] 11 behavioral stories


## 🗓 Week 11 — Math, Geometry & Design
**Goal: Handle variety confidently**

### Monday (Day 51) — Math
- [ ] #202 Happy Number (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-202%5D%20Happy%20Number%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Two%20pointers%20/%20set%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #066 Plus One (E) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-066%5D%20Plus%20One%20%28E%29&body=Problem%20URL%3A%0APattern%3A%20Math%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #050 Pow(x, n) (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-050%5D%20Pow%28x%2C%20n%29%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Fast%20power%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #043 Multiply Strings (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-043%5D%20Multiply%20Strings%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Simulation%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Netflix – Part 1 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Netflix%20%E2%80%93%20Part%201&body=Video%20catalog%2C%20search)

### Tuesday (Day 52) — Geometry & Matrix
- [ ] #048 Rotate Image (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-048%5D%20Rotate%20Image%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Matrix%20in-place%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #054 Spiral Matrix (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-054%5D%20Spiral%20Matrix%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Simulation%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #073 Set Matrix Zeroes (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-073%5D%20Set%20Matrix%20Zeroes%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20O%281%29%20space%20trick%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #149 Max Points on a Line (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-149%5D%20Max%20Points%20on%20a%20Line%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Geometry%20%2B%20hash%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Practical**
- [ ] Implement video metadata service + search — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20video%20metadata%20service%20%2B%20search&body=Elasticsearch%20basics)

### Wednesday (Day 53) — Strings
- [ ] #068 Text Justification (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-068%5D%20Text%20Justification%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20/%20string%20build%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #273 Integer to English Words (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-273%5D%20Integer%20to%20English%20Words%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Decomposition%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #006 Zigzag Conversion (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-006%5D%20Zigzag%20Conversion%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Indexing%20pattern%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #012 Integer to Roman (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-012%5D%20Integer%20to%20Roman%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Greedy%20mapping%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**System Design**
- [ ] Design Netflix – Part 2 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Netflix%20%E2%80%93%20Part%202&body=Recommendation%20engine%20basics)

### Thursday (Day 54) — Design-y Problems
- [ ] #528 Random Pick with Weight (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-528%5D%20Random%20Pick%20with%20Weight%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Prefix%20sums%20%2B%20binary%20search%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #535 Encode and Decode TinyURL (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-535%5D%20Encode%20and%20Decode%20TinyURL%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Hash%20%2B%20base62%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #460 LFU Cache (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-460%5D%20LFU%20Cache%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20HashMap%20%2B%20DLL%20%2B%20buckets%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #1268 Search Suggestions System (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-1268%5D%20Search%20Suggestions%20System%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Trie%20%2B%20prefix%20sort%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

**Evening**
- [ ] Behavioral: STAR #12 (learn & be curious) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%3A%20STAR%20%2312%20%28learn%20%26%20be%20curious%29&body=What%20did%20you%20try%3F)
- [ ] Practice design explanations — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Practice%20design%20explanations&body=Focus%20on%20tradeoffs)

### Friday (Day 55) — Complex + Lab
- [ ] #227 Basic Calculator II (M) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-227%5D%20Basic%20Calculator%20II%20%28M%29&body=Problem%20URL%3A%0APattern%3A%20Stack%20/%20parsing%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #772 Basic Calculator III (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-772%5D%20Basic%20Calculator%20III%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Stack%20/%20precedence%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)
- [ ] #282 Expression Add Operators (H) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=%5BNC-282%5D%20Expression%20Add%20Operators%20%28H%29&body=Problem%20URL%3A%0APattern%3A%20Backtracking%20%2B%20eval%0ATime%3A%20__m%0AResult%3A%20%E2%9C%85/%E2%9A%A0%EF%B8%8F/%E2%9D%8C%0AKey%20idea%3A%0APitfalls%3A%0ARedo%20on%3A%20yyyy-mm-dd)

```python
# Build: Recommendation Service
- Collaborative filtering (basic)
- Content-based filtering
- A/B testing framework
- Real-time updates
- Performance metrics
```


**Week 11 Deliverables**
- [ ] 20 problems solved
- [ ] Netflix design complete
- [ ] Recommendation engine working
- [ ] String manipulation mastery


## 🗓 Week 12 — Final Push & Integration
**Goal: Peak problem‑solving speed**

### Monday (Day 56) — Company-Specific Problems
- [ ] Pick 4 problems from target companies — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Pick%204%20problems%20from%20target%20companies&body=List%20chosen%20problems%20and%20rationale)

**System Design**
- [ ] Design WhatsApp – Complete — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20WhatsApp%20%E2%80%93%20Complete&body=E2E%20encryption%2C%20delivery%20guarantees)

### Tuesday (Day 57) — More Company Problems
- [ ] Pick 4 additional company-specific problems — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Pick%204%20additional%20company-specific%20problems&body=Focus%20on%20weak%20areas)

**Practical**
- [ ] Implement end-to-end encryption demo — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Implement%20end-to-end%20encryption%20demo&body=Key%20exchange%20protocol%20sketch)

### Wednesday (Day 58) — Mixed Review
- [ ] Redo 5 hardest problems overall — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Redo%205%20hardest%20problems%20overall&body=Timebox%3A%20E15/M25/H40)

**System Design**
- [ ] Design Discord — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Design%20Discord&body=Voice%20%2B%20text%20channels%3B%20presence)

### Thursday (Day 59) — Mock Interview Day
- [ ] 2 coding problems (45 min) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=2%20coding%20problems%20%2845%20min%29&body=Use%20interview%20timer)
- [ ] System design (45 min) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=System%20design%20%2845%20min%29&body=Record%20%26%20self-review)
- [ ] Behavioral round (45 min) — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Behavioral%20round%20%2845%20min%29&body=STAR%20delivery)

### Friday (Day 60) — Final Lab + Review
```python
# Build: Complete Observability Stack
- Distributed tracing (OpenTelemetry)
- Metrics (Prometheus/Grafana)
- Logs (ELK stack)
- Alerts (PagerDuty integration)
- SLO/SLI dashboards
```


**Weekend Review**

- [ ] Portfolio project polish — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Portfolio%20project%20polish&body=README%2C%20screenshots%2C%20demo%20video)
- [ ] Update resume with projects — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Update%20resume%20with%20projects&body=Results%2C%20impact%2C%20metrics)
- [ ] Plan Phase 3 — [Open issue](https://github.com/wenhanwu26/technical-study/issues/new?title=Plan%20Phase%203&body=Targets%2C%20mocks%2C%20company%20list)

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
