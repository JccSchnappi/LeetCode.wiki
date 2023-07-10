class Solution {
public:
    int threeSumClosest(vector<int>& nums, int target) {
        int le, ri;
        std::sort(nums.begin(), nums.end());
        uint32_t sum, ret;
        uint32_t min_diff = 1e6;
        
        for (int i = 0; i < nums.size(); i++) {
            le = i + 1;
            ri = nums.size() - 1;
            while (le < ri) {
                sum = nums[i] + nums[le] + nums[ri];
                if (sum < target) {
                    le++;
                } else if (sum > target) {
                    ri--;
                } else {
                    break;
                }
            }
            if (abs(sum-target) < min_diff) {
                min_diff = abs(sum-target);
                ret = sum;
            } else if (sum-target == 0) {
                return sum;
            }

        }
        return ret;
    }
};