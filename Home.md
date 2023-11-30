class Solution {
public:
    int networkDelayTime(vector<vector<int>>& times, int n, int k) {
        vector<vector<pair<int, int>>> map(n);
        vector<int> path(n,0);
        for (auto i : times) {
            map[i[0]].push_back(make_pair(i[1], i[2]));
        }
        queue<int> q;
        q.push(k);
        path[k-1] = 1;
        int ind = 0;
        pair<int, int> curt_vec;
        int curt_node;
        while (q.size() > 0) {
            curt_node = q.front() - 1;
            for (ind = 0; ind < times[curt_node].size(); ind++) {
                curt_vec = map[curt_node][ind];
                if (path[curt_vec.first-1] == 0 || path[curt_node] + curt_vec.second < path[curt_vec.first-1]) {
                    path[curt_vec.first-1] = path[curt_node] + curt_vec.second;
                    q.push(curt_vec.first);
                }
            }
            q.pop();
        }
        int ret = -1;
        for (auto j : path) {
            if (j == 0) {
                return -1;
            } else if (j > ret) {
                ret = j;
            }
        }
        return ret;


    }
};