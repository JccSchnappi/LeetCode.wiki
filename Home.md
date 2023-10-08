
class Solution {
    // abc,def,ghi,jkl,mno,pqrs,tuv,wxyz
public:
    vector<string> letterCombinations(string digits) {
        if (digits.size() == 0) {
            return vector<string>{""};
        }

        vector<string> ret;

        for (auto j : digits) {
            auto jj = int( j - '2');
            dp_func(ret, map[int( j - '2')]);
        }
        return ret;
        // int sum = num2size(digits[0]);
        // for (auto k = 1; k < digits.size(); k++) {
        //     sum *= num2size(digits[k]);
        // }

        // int ind = 0;
        // int step = 1;
        // vector<string> ret(sum);
        // for (auto j : digits) {
        //     ind = int( j - '2');

        // }
    }

private:
    void dp_func(vector<string> &ret, string ch) {
        if (ret.size() == 0) {
            for(auto j : ch) {
                ret.push_back(string(1,j));
            }
            return;
        }

        
        for (int k = 0; k < ret.size();k++) {
            ret[k].push_back(ch[0]);
        }
        vector<string> temp = ret;
        for (int j = 1; j < ch.size(); j++) {
            for (int k = 0; k < temp.size();k++) {
                temp[k].pop_back();
                temp[k].push_back(ch[k]);
            }
            ret.insert(ret.end(), temp.begin(), temp.end());
        }

    }

    vector<string> map = {"abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};

    int num2size(char in) {
        if (in == '7' || in == '9') {
            return 4;
        } else {
            return 3;
        }
    }

};
