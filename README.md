# inshalJavaProjects
//magicSquareCheck code for a 2d array of matrix 3*3
public class magicSquareChecker {
    public static void main(String[] args) {
        int[][] a = {{1, 5, 9}, {7, 6, 2}, {4, 3, 8}};
        int[][] b = {{2, 7, 6}, {4, 3, 1}, {5, 8, 9}};
        int[][] c = new int[3][3];

        // Adding the two arrays
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                c[i][j] = a[i][j] + b[i][j];
            }
        }

        // Printing the resultant array
        System.out.println("Resultant Array:");
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                System.out.print(c[i][j] + " ");
            }
            System.out.println();
        }

        // Checking if the resultant array is a magic square
        int magicSum = 0;
        boolean isMagic = true;

        // Calculate the sum of the first row
        for (int j = 0; j < 3; j++) {
            magicSum += c[0][j];
        }

        // Check rows
        for (int i = 0; i < 3; i++) {
            int rowSum = 0;
            for (int j = 0; j < 3; j++) {
                rowSum += c[i][j];
            }
            if (rowSum != magicSum) {
                isMagic = false;
                break;
            }
        }

        // Check columns
        if (isMagic) {
            for (int j = 0; j < 3; j++) {
                int colSum = 0;
                for (int i = 0; i < 3; i++) {
                    colSum += c[i][j];
                }
                if (colSum != magicSum) {
                    isMagic = false;
                    break;
                }
            }
        }

        // Check main diagonal
        if (isMagic) {
            int diag1Sum = 0;
            for (int i = 0; i < 3; i++) {
                diag1Sum += c[i][i];
            }
            if (diag1Sum != magicSum) {
                isMagic = false;
            }
        }

        // Check secondary diagonal
        if (isMagic) {
            int diag2Sum = 0;
            for (int i = 0; i < 3; i++) {
                diag2Sum += c[i][2-i];
            }
            if (diag2Sum != magicSum) {
                isMagic = false;
            }
        }

        // Print result
        if (isMagic) {
            System.out.println("The resultant array is a magic square.");
        } else {
            System.out.println("The resultant array is not a magic square.");
        }
    }
}
