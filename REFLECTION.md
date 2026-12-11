# REFLECTION

1. The [] trap. indexOf uses count and at. Say someone changed it to return index [name];.
      What would your program do when a user types a name that is not in the network? Be specific
      about what happens to index_.

When a user types a name that is not in the network and index [name] is returned, it would add whatever the name variable contains to the unordered_map with an integer value of 0. That means instead of checking whether a name is in the network, it adds it, which can affect the network in unplanned ways. 

2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network.
   Which one does your program print? Explain why, using what you know about addEdge and
   BFS.

The program prints the path Kai -> Luz -> Milo -> Nia as opposed to the Kai -> Jade -> Milo -> Nia path due to the fact that we are using BFS (which visits the neighbors of a vertex by the order the edges appear in the adjacency list) and addEdge works by adding to the front of the chain so that the operation of adding it is O(1). Due to the sdsu_network.txt file, Jade is added first, then Luz is added in front of Jade, meaning Luz is the path that gets picked.

3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network
   where DFS would print a longer path.

Degrees of separation uses BFS instead of DFS despite DFS possibly printing a longer path because BFS gives the shortest possible path. That means that a degree of separation of 4, when using BFS, is the shortest possible path between two people and isn't a possibly inefficient way of getting from one person to the other. A network where DFS would print a longer path is if a person A in a graph is friends with C and B, B is friends with D, D is friends with E, and C is friends with E. With that, running DFS on A would get you A-> B -> D -> E (assuming that the visit order is alphabetical) which is 3 degrees of separation. However, BFS would get you A-> C-> E which is 2 degrees of separation.

4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation?
   Your load looks up two names in index for every FRIENDS line. With P people and F friend-
   ships, what is the Big O of load on average? What would it be if every name landed in the
   same bucket?

The big O of one call to degreesOfSeparation is O(V+E) because each vertex is looked at most once and each friendship (edge) is looked at most twice. That is O(V + E).  As for load, the big O would be O (P + FP) as every PERSON is checked at most once and the friendships would potentially be looked at by each person P. If every name landed in the same bucket, the people would be looked at 1 times except each operation could take O(P) in the worst case (giving P^2) and the friendships would potentially be looked at by each person (P) giving O(P^2 + FP).

5. Double pointers. adj_ is a Node<int>**. In PA2, choices was a Scene<T>**. What is
   the same about them, and what is different? Why is adj_ sized to capacity and not to the
   number of friendships?

The similarities between adj_ and choices_ is that they're both double pointers that have data structures that are a collection of pointers to different objects and both have dynamic memory allocation. The biggest differences are what the collections are (linkedlist vs array) and their use cases. adj_ is sized to capacity_ rather than the number of friendships because it is possible for a person to exist that doesn't have any friends, and they would still need to be counted in adj_.

6. Your network. Describe your network in two or three sentences. Run all three questions
   on it. What did the program tell you that you did not expect?

My network is based on characters from the Marvel Cinematic Universe. It consists of 2 disconnected groups and separates them mostly by OG avengers and the rest of the characters. The answer to the first question "How are these two people connected?" can be done with Frank and Yelena, as it has 4 degrees of separation (Frank -> Matt -> Stephen -> Wanda -> Yelena). For the two mutual friends, this can be done with Tony as he has 2 mutual friends with Thor in Bruce and Steve. The friend groups are 2 and they are Bruce, Bucky, Carol, Rhodey, Sam, Steve, Thor, and Tony and the second group is Frank, Groot, Matt, Peter, Stephen, Wanda, and Yelena. Something the program told me that I did not expect was that inputting Tony, Thor, Bruce, or Steve into the friend suggestions portion gave 2 for all of them. I didn't realize I had made the network in that way.

# Hash Report

## For the sample network
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3

## For my network
Names: 15
Buckets: 29
Load factor: 0.517241
Bucket 0: # Frank
Bucket 3: # Matt
Bucket 5: # Thor
Bucket 7: # Groot
Bucket 10: ## Bruce Bucky
Bucket 11: # Sam
Bucket 12: # Yelena
Bucket 13: ## Peter Wanda
Bucket 19: # Tony
Bucket 22: ## Carol Steve
Bucket 26: # Stephen
Bucket 27: # Rhodey
Longest chain: 2

# For the experiment

I kept adding people until I hit 30 people, then the buckets went from 29 to 59. The load factor before the 30th was 1. Right after, it was 0.508475. This happened because after the load factor became 1, rehashing occurred, which is when the size of the hashtable is increase and the indices of the updated current size are redistributed. 
