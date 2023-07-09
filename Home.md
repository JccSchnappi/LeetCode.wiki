class Solution {
public:
    void nextPermutation(vector<int>& nums) {

        if (nums.size() == 1) {
            return;
        }

        int lib[101] = {};
        int min_ptr;
        for (auto j : nums) {
            lib[j]++;
        }
        for (int i = 0; i <= 100; i++) {
            if (lib[i] != 0) {
                min_ptr = i;
                break;
            }
        }
        for (auto j = nums.size()-1; j > 0; j--) {
            if (nums.at(j) != min_ptr) {
                for (auto k = j; k >= 0; k--) {
                    if (nums.at(k) < nums.at(j)) {
                        std::swap(nums[j], nums[k]);
                        std::sort(nums.begin()+k+1, nums.end());
                        return;
                    }
                }
            } else {
                lib[min_ptr]--;
                if (lib[min_ptr] == 0) {
                    for (; min_ptr <= 100; min_ptr++) {
                        if (lib[min_ptr] != 0) {
                            break;
                        }
                    }
                }
            }
        }
        std::sort(nums.begin(), nums.end());
        return;
            
    }
};