class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        vector<vector<int>> ret;
        ret.push_back(intervals[0]);
        if (intervals.size() == 1) {
            return ret;
        }

        for (int j = 1; j < intervals.size(); j++) {
            // insert into ret
            if (intervals[j][1] < ret[0][0]) {
                ret.insert(ret.begin(), intervals[j]);
            } else if (intervals[j][0] > ret.back().at(1)) {
                ret.push_back(intervals[j]);
            } else {
                while ()
            }
        }
        
    }

private:

};