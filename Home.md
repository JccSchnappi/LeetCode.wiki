

#include <iostream>
#include <vector>
#include <cmath>

using std::vector;
using std::cout;
using std::endl;
using std::string;

class Solution {
public:

    int MiniCombine(vector<vector<int>>& ret, int start, int end, int num) {
        int temp_start = start;
        int total_len = 0;
        int len;
        if (end-start+1 == num) {
            vector<int> temp;
            for (start; start <= end; start++) {
                temp.push_back(start);
            }
            ret.push_back(temp);
            return 1;
        }
        if (num == 1) {
            vector<int> temp;
            for (start; start <= end; start++) {
                ret.push_back(vector<int>{start});
            }
            return end-temp_start+1;
        }
        for (start; start <= end; start++) {
            len = MiniCombine(ret, start+1, end, num-1);
            for (len; len > 0; len--) {
                ret.at(ret.size()-len).push_back(start);  
            }
            total_len += len;
        }
        return total_len;
        
    }

    vector<vector<int>> combine(int n, int k) {
        vector<vector<int>> ret;
        
        auto len = MiniCombine(ret, 1, n, k);
        cout << len << endl;
        
        return ret;
    }
};


int main() {
    Solution solu;
    auto ret1 = solu.combine(1, 1);
    for (auto j : ret1) {
        for (auto k : j) {
            cout << k << endl;
        }
        
    }

    return 1;
}