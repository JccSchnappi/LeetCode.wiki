class Solution {
public:
    string reverseWords(string s) {
        int right = s.size() - 1;
        int left = right;
        string ret;

        int count = 0;

        while (right >= 0) {
            
            if (s[right] == ' ') {
                right--;
                left = right;if (count == 2) return ret + to_string(right);
                continue;
                
            }
            
            while (left >= 0) {
                if (s[left] != ' ') {
                    left--;
                } else {
                    break;
                }
            }
            
            ret = ret + s.substr(left+1, right-left) + " ";
            right = left;
            count++;
            
        }
        ret.erase(ret.end());
        return ret;
    }
};