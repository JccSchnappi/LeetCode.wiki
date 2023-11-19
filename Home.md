class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = nums.size()-1;
        int midpoint = 0;

        while (left < right - 1) {
            midpoint = (left + right) >> 1;
            if (target < nums[midpoint]) {
                if (target > nums[left]) {
                    right = midpoint;
                } else if (nums[midpoint] > nums[left]) {    
                    left = midpoint;
                } else {
                    right = midpoint;
                }
            } else {
                if (nums[midpoint] > nums[left]) {
                    left = midpoint;
                } else if (target < nums[right]) {
                    left = midpoint;
                } else {
                    right = midpoint;
                }
            }
        }
        if (nums[left] == target) {
            return left;
        } else if (nums[right] == target) {
            return right;
        } else {
            return -1;
        }
    }
};