 vector<string> ambiguousCoordinates(string s) {
        vector<string> ret;
        for (uint32_t i = 1; i < s.length() - 2; i++) {
            for (uint32_t j = i; j < s.length() - 2; j++) {
                for (uint32_t k = j + 1; k < s.length() - 1; k++) {
                    if (checkNumber(s.substr(1,i-0), s.substr(i+1,j-i)) && checkNumber(s.substr(j+1,k-j), s.substr(k+1,s.length()-2-k))) {
                        // std::cout << (s.substr(i,j)) << std::endl;
                        ret.push_back("(" + s.substr(1,i-0) + ((s.substr(i+1,j-i).length()>0) ? "."+s.substr(i+1,j-i) : "") + ", "
                            + s.substr(j+1,k-j) + ((s.substr(k+1,s.length()-2-k).length()>0) ? "."+s.substr(k+1,s.length()-2-k) : "") + ")");
                    }
                }
            }
        }
        return ret;
    }

    bool checkNumber(string str1, string str2) {
        if (str1.length() > 1 && str1.at(0) == '0' && str1.at(1) == '0') {
            return false;
        }
        if (str2.length() > 0 && str2.back() == '0') {
            return false;
        }
        return true;
    }