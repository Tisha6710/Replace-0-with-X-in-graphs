# Replace-0-with-X-in-graphs
package Graphs;

public class Replace0WithX {

    // DFS function
    static void dfs(int row, int col, int vis[][], char mat[][], int delrow[], int delcol[]) {
        vis[row][col] = 1;
        int n = mat.length;
        int m = mat[0].length;

        // check for top, right, bottom, left
        for (int i = 0; i < 4; i++) {
            int nrow = row + delrow[i];
            int ncol = col + delcol[i];
            if (nrow >= 0 && nrow < n && ncol >= 0 && ncol < m &&
                vis[nrow][ncol] == 0 && mat[nrow][ncol] == '0') {
                dfs(nrow, ncol, vis, mat, delrow, delcol);
            }
        }
    }

    // Function to replace surrounded '0' with 'X'
    static char[][] fill(int n, int m, char mat[][]) {
        int delrow[] = {-1, 0, +1, 0};
        int delcol[] = {0, 1, 0, -1};
        int vis[][] = new int[n][m];

        // traverse first row and last row
        for (int j = 0; j < m; j++) {
            if (vis[0][j] == 0 && mat[0][j] == '0') {
                dfs(0, j, vis, mat, delrow, delcol);
            }
            if (vis[n-1][j] == 0 && mat[n-1][j] == '0') {
                dfs(n-1, j, vis, mat, delrow, delcol);
            }
        }

        // traverse first col and last col
        for (int i = 0; i < n; i++) {
            if (vis[i][0] == 0 && mat[i][0] == '0') {
                dfs(i, 0, vis, mat, delrow, delcol);
            }
            if (vis[i][m-1] == 0 && mat[i][m-1] == '0') {
                dfs(i, m-1, vis, mat, delrow, delcol);
            }
        }

        // finally replace unvisited '0' with 'X'
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (vis[i][j] == 0 && mat[i][j] == '0') {
                    mat[i][j] = 'X';
                }
            }
        }
        return mat;
    }

    // Main method
    public static void main(String[] args) {
        char mat[][] = {
            {'X', 'X', 'X', 'X'},
            {'X', '0', '0', 'X'},
            {'X', 'X', '0', 'X'},
            {'X', '0', 'X', 'X'}
        };

        int n = mat.length;
        int m = mat[0].length;

        char ans[][] = fill(n, m, mat);

        System.out.println("Resultant Matrix:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                System.out.print(ans[i][j] + " ");
            }
            System.out.println();
        }
    }
}
