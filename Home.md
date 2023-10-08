
class Solution {
    // abc,def,ghi,jkl,mno,pqrs,tuv,wxyz
private:
    const string letterMap[8] = {
        "abc",
        "def", 
        "ghi", 
        "jkl", 
        "mno", 
        "pqrs", 
        "tuv", 
        "wxyz"
    };
    vector<string> ret;

    void dfs(vector<string>& ret, int index, const string& digits, string& path) {
        if (index == digits.size()) {
            ret.push_back(path);
            return;
        }

        string temp = letterMap[int(digits[index] - '2')];
        for (int j = 0; j < temp.size(); j++) {
            path.push_back(temp[j]);
            dfs(ret, index+1, digits, path);
            path.pop_back();
        }
        return;
    }

public:
    vector<string> letterCombinations(string digits) {
        if (digits.size() == 0) return ret;

        string path = "";
        dfs(ret, 0, digits, path);
        return ret;
    };


};