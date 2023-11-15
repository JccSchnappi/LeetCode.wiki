

class Solution {
public:
    string countAndSay(int n) {
        string ret("1");
        while (n > 1) {
            countAdd(ret);
            n--;
        }
        return ret;
    }

private:
    void countAdd(string& in) {
        string ret;
        int len = in.size();
        int count = 1;
        int val = in.front();
        for (auto i = 1; i < in.size(); i++) {
            if (in[i] != val) {
                ret.push_back('0' + count);
                ret.push_back(val);
                val = in[i];
                count = 1;
            } else {
                count++;
            }
        }
        ret.push_back('0' + count);
        ret.push_back(val);
        in = ret;
    }
    
};
