string longestPalindrome(string s) {
        uint32_t le = 0, ri = 0;
        uint32_t temp_le;
        bool fail_flag = false;
        for (uint32_t i = s.length(); i > 0; i--) {
            le = 0;
            for (; le <= s.length()-i; le++) {
                // check sub str
                fail_flag = false;
                temp_le = le;
                ri = temp_le + i - 1;
                while (temp_le < ri) {
                    if (s.at(temp_le) != s.at(ri)) {
                        fail_flag = true;
                        break;
                    } else {
                        temp_le++;
                        ri--;
                    }
                }
                if (!fail_flag) {
                    return s.substr(le, i);
                }
            }
        }
    }