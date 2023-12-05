class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        vector<vector<string>> ret;
        if (strs.size() == 0) return ret;

        unordered_map<int, vector<int>> hash_map;
        vector<int> map(26,0);
        vector<int> count;
        vector<string> temp;
        int hash;
        int kernel;
        for (int i = 0; i < strs.size(); i++) {
            map = vector<int> (26,0);
            count.clear();
            hash = 0;
            for (auto j : strs[i]) {
                map[j - 'a']++;    
                
            }
            for (int j = 0; j < map.size(); j++) {
                if (j % 2 == 0 && j % 3 == 0) {
                    kernel = 12;
                } else {
                    kernel = 3;
                }
                hash += (map[j] * map[j] * map[j]) * j * j * kernel;
                hash = hash >> 1; 
            }


            
            if (hash_map.find(hash) != hash_map.end()) {
                count.push_back(i);
                hash_map.insert(make_pair(hash, count));
            } else {
                hash_map[hash].push_back(i);
            }
        }

        for (auto vk : hash_map) {
            temp.clear();
            for (auto j : vk.second) {
                temp.push_back(strs[j]);
            }
            ret.push_back(temp);
        }
        return ret;

    }
};