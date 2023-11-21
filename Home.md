class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        if (nums.size() <= 2) return nums.size()-1;

        auto iter = nums.begin();
        int temp = *iter;
        int count = 1;
        iter++;
        while (iter < nums.end()) {
            if (*iter != temp) {
                temp = *iter;
                count = 1;
            } else {
                count++;
                if (count > 2) {
                    nums.erase(iter);
                }
            }
        }
        return nums.size()-1;
    }
};