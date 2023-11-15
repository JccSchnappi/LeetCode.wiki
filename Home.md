
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        // unordered_map<int, int> hash
        vector<int> map(nums.size(), 1);

        for (auto x : nums) {
            if (x > 0 && x - 1 < nums.size()) {
                map[x - 1] = 0;
            }
        }
        for (auto i = 0; i < map.size(); i++) {
            if (map[i] != 0) {
                return i+1;
            }
        }
        return map.size() + 1;
    }
};
