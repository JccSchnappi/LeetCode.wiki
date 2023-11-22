class Solution {
public:
    int hIndex(vector<int>& citations) {
        sort(citations.begin(), citations.end());
        // int start = 0;
        // while (start < citations.size()) {
        //     if (citations[start] != 0) {
        //         break;
        //     }
        //     start++;
        // }
        int ret = 0;
        for (auto j = citations.size()-1; j >= 0; j++) {
            if (citations[j] < ret || (citations[j] == 0 && ret == 0)) {
                return ret;
            } else {
                ret++;
            }
        }
        return ret;
    }
};