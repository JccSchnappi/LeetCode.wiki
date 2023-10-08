
class Solution {
public:
    vector<string> generateParenthesis(int n) {
        return dp_func(2*n + 1, 0, "");


    }

private:
    vector<string> dp_func(int n, int left_count, string prefix) {
        n = n-1;
        // return branch
        if (n==0) {
            return vector<string> {prefix};
        }
        // pruning 
        // 1. n < left_count
        // 2. left_count == 0
        if (n == left_count) {
            return dp_func(n, --left_count, prefix + ")");
        } else if (left_count == 0) {
            return dp_func(n, ++left_count, prefix + "(");
        } else { 
            vector<string> vec1, vec2, vec3;

            vec1 = dp_func(n, left_count-1, prefix + ")");
            vec2 = dp_func(n, left_count+1, prefix + "(");
            vec3.insert(vec3.end(), vec1.begin(), vec1.end());
            vec3.insert(vec3.end(), vec2.begin(), vec2.end());
            return vec3;
        }
    }
};
