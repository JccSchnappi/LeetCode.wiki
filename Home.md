class Solution {
public:
    vector<int> searchRange(vector<int>& nums, int target) {
        // int left = -1;
        // int right = -1;

        // for (int i = 0; i < nums.size(); i++) {
        //     if (nums[i] == target && left == -1) {
        //         left = i;
        //         right = i;
        //     } else if (nums[i] == target) {
        //         right = i;
        //     }
        // }
        // return vector<int> {left, right};
        int left = 0;
        int right = nums.size()-1;
        int midpoint = 0;
        int ind = 0;
        while (left < right) {
            midpoint = (left + right) >> 1;
            if (nums[midpoint] == target) {
                ind = midpoint;
                break;
            } else if (nums[midpoint] > target) {
                right = midpoint;
            } else if (nums[midpoint] < target) {
                left = midpoint;
            }
        }

        if (ind != 0) {
            left = ind;
            right = ind;
            while (left-1 >= 0) {
                if (nums[left-1] != nums[left]) {
                    break;
                } else {
                    left--;
                }
            }
            while (right+1 < nums.size()) {
                if (nums[right+1] != nums[right]) {
                    break;
                } else {
                    right++;
                }
            }
            return vector<int> {left, right};
        } else {
            return vector<int> {-1,-1};
        }
    }
};