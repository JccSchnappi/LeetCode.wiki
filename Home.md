class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int ptr = nums.size()-1;
        int j = 0;
        for (; j <= ptr; j++) {
            if (nums.at(j) == val) {
                while (ptr >= 0 && nums.at(ptr) == val) {
                    ptr--;
                }
                if (j < ptr) {
                    swap(nums.at(j), nums.at(ptr));
                } else {
                    return j - 1;
                }
            }
        }
        return j;
    }
};