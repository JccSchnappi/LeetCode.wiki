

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
        int len = in.size();
        int count = 1;
        int val = in.front();
        for (auto i = 1; i < in.size(); i++) {
            if (in[i] != val) {
                in.push_back('0' + count);
                in.push_back('0' + val);
                val = in[i];
                count = 1;
            } else {
                count++;
            }
        }
        in.push_back('0' + count);
        in.push_back(val);
        in.erase(in.begin(), in.begin() + len);
    }
    
};
