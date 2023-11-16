class Solution {
public:
    bool canJump(vector<int>& nums) {
        return dp(nums, nums.size()-1, 0);
    }

private: 
    bool dp(vector<int>& nums, int right_bound, int step) {
        if (right_bound == 0) {
            if (nums[0] >= step) {
                return true;
            } else {
                return false;
            }
        }
        for (auto i = right_bound-1; i >= 0; i--) {
            if (nums[i] >= right_bound - i) {
                return dp(nums, i, right_bound - i);
            } else {
                return false;
            }
        }
        return false;
    }
};