class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        
        int left = 0;
        int right = 0;
        int temp = nums[0];
        int ret = nums.size() + 1;
        
        while (right < nums.size() && left <= right) {
            if (temp >= target) {
                ret = min(right - left + 1, ret);
                temp -= nums[left];
                left++;
            } else {
                right++;
                temp += nums[right];
            }
        }
        if (ret == nums.size() + 1) {return 0;}
        return ret;
    }
};