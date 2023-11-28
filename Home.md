class Solution {
public:
    bool wordPattern(string pattern, string s) {
        if (s.size() == 1) return true;

        unordered_map<char, string> dict;
        int left = 0;
        int pattern_ind = 0;
        string word;
        for (int i = 1; i < s.size(); i++) {
            if (s[i] == ' ' || i == s.size() - 1) {
                word = s.substr(left, i-left);
                if (dict.count(pattern[pattern_ind]) == 0) {
                    dict.insert(make_pair(pattern[pattern_ind], word));
                } else if (dict[pattern[pattern_ind]] != word) {
                    return false;
                }
                pattern_ind++;
                left = i+1;
            }
        }
        return false;
    }
};