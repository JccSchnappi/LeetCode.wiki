    string longestPalindrome(string s) {
        int max_len = 0;
        int max_ind = 0;
        int len = 0;
        for (int i = 0; i < s.length(); i++) {
            len = 0;
            while (i-len >= 0 && i+len < s.length() && s.at(i-len) == s.at(i+len)) {
                len++;
            }
            if (len-1 > max_len) {
                max_len = len-1;
                max_ind = i;
            }
        }
        return s.substr(max_ind-max_len, 2*max_len+1);
    }