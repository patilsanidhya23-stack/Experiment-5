# Experiment-5
#include <stdio.h>

#include <stdlib.h>

 

#define MAX 100

 

int adjMatrix[MAX][MAX]; // Adjacency Matrix

int visited[MAX];        // Visited array for DFS

int queue[MAX];          // Queue array for BFS

int front = -1, rear = -1;

 

// Function to add an edge between buildings

void addEdge(int src, int dest) {

   adjMatrix[src][dest] = 1;

   adjMatrix[dest][src] = 1; // Assuming undirected graph

}

 

// BFS traversal

void bfs(int start, int numBuildings) {

   int i;

   int visitedBFS[MAX] = {0};

 

   front = rear = 0;

   queue[rear++] = start;

   visitedBFS[start] = 1;

 

   printf("BFS Traversal:\n");

 

   while (front < rear) {

       int current = queue[front++];

       printf("Building %d ", current);

 

       for (i = 0; i < numBuildings; i++) {

           if (adjMatrix[current][i] == 1 && !visitedBFS[i]) {

               queue[rear++] = i;

               visitedBFS[i] = 1;}

   }

printf("\n");

}

 

// DFS traversal (recursive)

void dfs(int current, int numBuildings) {

   int i;

   visited[current] = 1;

   printf("Building %d ", current);

 

   for (i = 0; i < numBuildings; i++) {

       if (adjMatrix[current][i] == 1 && !visited[i]) {

           dfs(i, numBuildings);

       }

   }

}

 

int main() {

   int numBuildings = 5;

 

   // Initialize adjacency matrix

   for (int i = 0; i < numBuildings; i++) {

       for (int j = 0; j < numBuildings; j++) {

adjMatrix[i][j] = 0;        }

   }

// Add paths (edges) between buildings

   addEdge(0, 1);

   addEdge(0, 2);

   addEdge(1, 3);

   addEdge(2, 4);

// Perform BFS starting from building 0

   bfs(0, numBuildings);

// Perform DFS starting from building 0

   for (int i = 0; i < numBuildings; i++) {

       visited[i] = 0; // Reset visited array for DFS

   }

   printf("DFS Traversal:\n");

   dfs(0, numBuildings);

   printf("\n");

return 0;

}
