markdown_content = """# 🏢 Take-Home Assessment: ConnectSphere Network Analysis

**Company:** ConnectSphere (A fictional growing professional networking platform)
**Role:** Data Scientist - Trust & Safety / Recommendation Systems
**Time Allotted:** 48 hours

## 📖 Background

Our platform allows users to follow each other, but recently we have been dealing with "follow-farming"—users creating thousands of fake bot accounts to follow themselves in order to appear as "Industry Leaders."

Currently, our search algorithm ranks users simply by counting their total number of followers (Degree Centrality). Because of the bots, low-quality users are showing up at the top of our search results.

## 🎯 The Task

We need you to implement a ranking algorithm that measures the *quality* and *influence* of a user's network, rather than just the raw volume of followers.

### Part 1: The Implementation (Algorithm)

1. Write a Python script to compute the **Eigenvector Centrality** (or PageRank) for all nodes in the provided network dataset.
2. You must implement the underlying mathematical logic (the Power Iteration method) from scratch using `numpy`.
3. *Optional/Bonus:* Verify your custom implementation by comparing your results against a standard graph library (like `NetworkX`).

### Part 2: The Business Analysis

1. Output a list of the Top 10 users ranked by sheer volume of followers (Degree Centrality).
2. Output a list of the Top 10 users ranked by influence (Eigenvector Centrality / PageRank).
3. **Identify the Anomaly:** Find at least one node (user) that ranks in the Top 10 for raw followers, but drops significantly when ranked by Eigenvector Centrality. Write a brief paragraph explaining *why* this user dropped in rank and what real-world behavior this represents.

---

## 🛠️ Resources to Complete the Task

If you actually want to try this out yourself, this is a classic data science portfolio project. Here is everything you need:

### 1. The Dataset
Companies usually provide a small proprietary dataset, but for practice, the industry standard is the **Stanford Large Network Dataset Collection (SNAP)**.

* **For Social Networks (Twitter Ego-net):** [Stanford SNAP: Social circles (ego-Twitter)](https://snap.stanford.edu/data/ego-Twitter.html)
  * *Details:* This contains real Twitter follow graphs. It is perfect for analyzing who follows whom and finding true influencers.
* **For Search Engines (Google Web Graph):** [Stanford SNAP: web-Google](https://snap.stanford.edu/data/web-Google.html)
  * *Details:* The actual web graph released by Google in 2002. Nodes are web pages, edges are hyperlinks.

### 2. The Tools
You will need two main Python libraries to build this:
* **`numpy`**: For the raw matrix math. You will convert the network into an Adjacency Matrix and multiply it repeatedly until it converges (this is called the Power Iteration method).
* **`networkx`**: The industry-standard Python library for graph analysis. It has a built-in PageRank function.
  * *Documentation:* [NetworkX PageRank Documentation](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html)

---

## 🧠 What the Interviewer is Looking For

They are not just testing if you can call `networkx.pagerank()`. They want to see:

* **Mathematical Intuition:** Do you understand that Eigenvector Centrality requires handling "dangling nodes" (people who follow nobody) to prevent the math from collapsing to zero? (This is why Google added a "damping factor" to create PageRank).
* **Business Logic:** Can you look at the math and translate it into a business insight? 
  * *Example:* "Node 452 is clearly a bot-farmer. They have 10,000 followers, but their Eigenvector score is near zero because those 10,000 followers don't follow anyone else."
"""

with open("ConnectSphere_Assessment.md", "w", encoding="utf-8") as f:
    f.write(markdown_content)

print("Generated ConnectSphere_Assessment.md")
