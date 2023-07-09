
class Solution {
public:
    void nextPermutation(vector<int>& nums) {

        if (nums.size() == 1) {
            return;
        }
        int max = nums.back();
        for (auto j = nums.size()-1 ; j >= 0; j--) {
            if (nums[j] >= max) {
                max = nums[j];
            } else {
                // find exchange point
                int sec_large = 200;
                int exchange_ind;
                for (auto k = j+1; k < nums.size(); k++) {
                    if (nums[k] > nums[j] && nums[k] < sec_large) {
                        sec_large = nums[k];
                        exchange_ind = k;
                    }
                }
                std::swap(nums[j], nums[exchange_ind]);
                std::sort(nums.begin()+j+1, nums.end());
                return;
            }
        }
        for (auto j = 0; j < nums.size()/2; j++) {
            std::swap(nums[j], *(nums.end()-1-j));
        }
        return;