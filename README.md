# CodeAlpha_Sakudu-Solver

#include <iostream>
using namespace std;

#define N 9

// Function to print the Sudoku grid
void printGrid(int grid[N][N]) {
    for (int row = 0; row < N; row++) {
        for (int col = 0; col < N; col++) {
            cout << grid[row][col] << " ";
        }
        cout << endl;
    }
}

// Check if number is safe to place
int isSafe(int grid[N][N], int row, int col, int num) {
    
    // Check row
  for (int x = 0; x < N; x++)
        if (grid[row][x] == num)
            return 0;

    // Check column
   for (int x = 0; x < N; x++)
        if (grid[x][col] == num)
            return 0;

  // Check 3x3 subgrid
    int startRow = row - row % 3;
    int startCol = col - col % 3;

  for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            if (grid[i + startRow][j + startCol] == num)
                return 0;

   return 1;
}

// Backtracking function
int solveSudoku(int grid[N][N]) {
    int row, col;
    int emptyFound = 0;

    // Find empty cell
   for (row = 0; row < N; row++) {
        for (col = 0; col < N; col++) {
            if (grid[row][col] == 0) {
                emptyFound = 1;
                goto FIND;
            }
        }
    }

FIND:
    if (!emptyFound)
        return 1;  // Puzzle solved

    // Try numbers 1 to 9
  for (int num = 1; num <= 9; num++) {
        if (isSafe(grid, row, col, num)) {
            grid[row][col] = num;
       if (solveSudoku(grid))
                return 1;
   // Backtrack
            grid[row][col] = 0;
        }
    }
    return 0;  // Trigger backtracking
}

int main() {
    int grid[N][N];

  cout << "Enter Sudoku Grid (use 0 for empty cells):\n";
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            cin >> grid[i][j];

   if (solveSudoku(grid)) {
        cout << "\nSolved Sudoku:\n";
        printGrid(grid);
    } else {
        cout << "No solution exists.";
    }

   return 0;
}
