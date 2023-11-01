
#include <algorithm>
#include <iostream>
#include <vector>
#include <cmath>

using std::vector;

using std::string;

using std::min;




class Solution {
public:
    vector<vector<int>> fourSum(vector<int>& nums, int target) {
        vector<vector<int>> ret;
        if (nums.size() < 4) return ret;

        sort(nums.begin(), nums.end());
        vector<int> prefix;
        checkSum(ret, nums, 0, target, prefix, 4);
    }

private:
    void checkSum(vector<vector<int>>& ret, vector<int>& nums, int startInd, int target, vector<int>& path, int count) {
        // pruning，如果剩余可用nums已经不可能，直接剪枝
        if (nums[startInd] > target) {
            return;
        }

        if (count == 2) {
            twoSum(ret, path, nums, startInd, target);
            return;
        } else {
            while (startInd + count <= nums.size()) {
                path.push_back(nums[startInd]);
                checkSum(ret, nums, startInd+1, target - nums[startInd], path, count-1);
                path.pop_back();
                startInd++;
            }
            
        }
        return;

    }


    void twoSum(vector<vector<int>>& ret, vector<int>& prefix, vector<int>& nums, int left, int target) {
        
        if (left >= nums.size()-1) return;
        
        int right = left + 1;

        while (left < right) {
            if (nums[left] + nums[right] < target && right < nums.size() - 1) {
                right++;
            } else if (nums[left] + nums[right] < target && right == nums.size() - 1) {
                left++;
            } else if (nums[left] + nums[right] > target) {
                left++;
            } else {
                prefix.push_back(nums[left]);
                prefix.push_back(nums[right]);
                ret.push_back(prefix);
                prefix.pop_back();
                prefix.pop_back();
                // 确保最后c d的结果不同
                int temp = nums[left];
                left++;
                while (left < nums.size() && nums[left] == temp) {
                    left++;
                }
                twoSum(ret, prefix, nums, left, target);
                return;
            }
        }
    }

};

