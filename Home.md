    int firstMissingPositive(vector<int>& nums) {
        int large = nums.size() + 1;
        for (int& x : nums) {
            if (x <= 0) {
                x = large;
            }
        }
        for (int i = 0; i < nums.size(); i++) {
            if (abs(nums[i]) <= nums.size()) {
                if (nums[abs(nums[i]) - 1] > 0) {
                    nums[abs(nums[i]) - 1] = -nums[abs(nums[i]) - 1];
                }
            }
        }

        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] > 0) {
                return i + 1;
            }
        }
        return large;

    }