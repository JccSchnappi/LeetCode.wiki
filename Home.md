class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        int temp;
        int len = matrix.size();
        int start = 0;
        while (start <= len % 2) {
            for (int j = start; j < len - start - 1; j++) {
                temp = matrix[start][j];
                matrix[start][j] = matrix[len-start-1][start];
                matrix[len-start-1][start] = matrix[len - start - 1][len - j - 1];
                matrix[len - start - 1][len - j - 1] = matrix[j][len - start - 1];
                matrix[j][len - start - 1] = temp;
            }
            
            start++;
        }
        return;
    }
};