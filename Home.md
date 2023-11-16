class Solution {
public:
    int jump(vector<int>& nums) {
        return dp(nums, nums.size()-1, 0, 0);
    }

private: 
    int dp(vector<int>& nums, int right_bound, int step, int count) {
        if (right_bound == 0) {
            if (nums[0] >= step) {
                return count++;
            } else {
                return 0;
            }
        }
        int ret = 0;
        for (auto i = 0; i < right_bound; i++) {
            if (nums[i] >= right_bound - i) {
                ret = dp(nums, i, right_bound - i, count+1);
                if (ret != 0) {
                    return ret;
                }
            }
        }
        return 0; //一定有解，理论上不会进这个
    }
};