    int firstMissingPositive(vector<int>& nums) {
        unordered_map<int, int> map;
        for (int& x : nums) {
            map[x] = 1;
        }
        
        int i = 1;
        while (i <= nums.size()) {
            if (map.find(i) == map.end()) {
                return i;
            }
            i++;
        }

        return i;

        


    }