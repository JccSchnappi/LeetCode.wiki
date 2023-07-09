

#include <iostream>
#include <vector>
#include <cmath>

using std::vector;

using std::string;

class Solution {
public:
    // string longestPalindrome(string s) {
    //     uint32_t le = 0, ri = 0;
    //     uint32_t temp_le;
    //     bool fail_flag = false;
    //     for (uint32_t i = s.length(); i > 0; i--) {
    //         le = 0;
    //         for (; le <= s.length()-i; le++) {
    //             // check sub str
    //             fail_flag = false;
    //             temp_le = le;
    //             ri = temp_le + i - 1;
    //             while (temp_le < ri) {
    //                 if (s.at(temp_le) != s.at(ri)) {
    //                     fail_flag = true;
    //                     break;
    //                 } else {
    //                     temp_le++;
    //                     ri--;
    //                 }
    //             }
    //             if (!fail_flag) {
    //                 return s.substr(le, i);
    //             }
    //         }
    //     }
    //     return s.at(0);
    // }
    string longestPalindrome(string s) {
        float max_len = 0;
        int max_ind = 0;
        int len = 0;
        int len2 = 0;
        bool single_flag = false;
        for (int i = 0; i < s.length(); i++) {
            len = 0;
            while (i-len >= 0 && i+len < s.length() && s.at(i-len) == s.at(i+len)) {
                len++;
            }
            len2 = 1;
            while (i-len2+1 >= 0 && i+len2 < s.length() && s.at(i-len2+1) == s.at(i+len)) {
                len2++;
            }
            
            if (len2-1 > max_len) {
                max_len = len2-1;
                max_ind = i;
                single_flag = true;
            }
            if (len-1 > max_len) {
                max_len = len-1;
                max_ind = i;
                single_flag = false;
            }
        }
        if (single_flag) {
            return s.substr(max_ind-max_len + 1, int(2*max_len));
        } else {
            return s.substr(max_ind-max_len, int(2*max_len)+1);
        }
        
    }
};


int main() {
    Solution solu;
    string str1 = "cbbd";
    string ret = solu.longestPalindrome(str1);
    std::cout << ret << " test "<< std::endl;

    return 1;
}