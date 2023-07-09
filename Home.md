
        if (nums.size() == 1) {
            return;
        }
        int max = nums.back();
        for (auto j = nums.size()-1 ; j > 0; j--) {
            if (nums[j] >= max) {
                max = nums[j];
            } else {
                std::swap(nums[j], nums[j+1]);
                std::sort(nums.begin()+j+1, nums.end());
                return;
            }
        }
        for (auto j = 0; j < nums.size()/2; j++) {
            std::swap(nums[j], *(nums.end()-1-j));
        }
        return;
