class Solution {
public:
    string intToRoman(int num) {
        int temp = 0;
        int count = 0;
        string ret;
        string dir = "IVXLCDM";
        int end_ind = 6;
        for (int i = 1000; i > 0; i/=10) {
            temp = num / i;
            num = num % i;

            if (temp < 4) {
                for (int j = 0; j < temp; j++) {
                    ret.push_back(dir[end_ind]);
                }
            } else if (temp == 4) {
                ret.push_back(dir[end_ind]);
                ret.push_back(dir[end_ind+1]);
            } else if (temp > 4 && temp < 9) {
                ret.push_back(dir[end_ind+1]);
                for (int j = 0; j < temp-5; j++) {
                    ret.push_back(dir[end_ind]);
                }
            } else if (temp == 9) {
                ret.push_back(dir[end_ind]);
                ret.push_back(dir[end_ind+2]);
            }

            end_ind = end_ind - 2;

        }
        return ret;
    }
};