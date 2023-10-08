
class Solution {
public:
    vector<string> generateParenthesis(int n) {
        vector<string> ret;
        dp_func(ret, 2*n, 0, "");
        return ret; 


    }

private:
    void dp_func(vector<string> &ret, int n, int left_count, string prefix) {
        // return branch
        if (n==0) {
            ret.push_back(prefix);
            return;
        }
        // pruning 
        // 1. n < left_count
        // 2. left_count == 0
        if (n == left_count) {
            dp_func(ret, n - 1, left_count - 1, prefix + ")");
        } else if (left_count == 0) {
            dp_func(ret, n - 1, left_count + 1, prefix + "(");
        } else {
            dp_func(ret, n - 1, left_count - 1, prefix + ")");
            dp_func(ret, n - 1, left_count + 1, prefix + "(");
        }
        return;
    }
};
