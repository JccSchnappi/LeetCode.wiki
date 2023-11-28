
class Solution {
public:
    bool wordPattern(string pattern, string s) {
        if (s.size() == 1) return true;

        unordered_map<string, char> dict;
        vector<int> pattern_dict(26,0);
        int left = 0;
        int pattern_ind = 0;
        string word;
        for (int i = 1; i < s.size(); i++) {
            if (s[i] == ' ' || i == s.size() - 1) {
                if (i == s.size() - 1) {
                    word = s.substr(left, i-left+1);
                } else {
                    word = s.substr(left, i-left);
                }
                
                if (dict.count(word) == 0) {
                    if (pattern_dict[pattern[pattern_ind] - 'a'] == 0) {
                        dict.insert(make_pair(word, pattern[pattern_ind]));
                        pattern_dict[pattern[pattern_ind] - 'a'] = 1;
                    } else {
                        return false;
                    }
                    
                } else if (dict[word] != pattern[pattern_ind]) {
                    return false;
                }
                pattern_ind++;
                left = i+1;
            }
        }
        return true;
    }
};
