class Solution {
public:
    int m, n;
    int maxCompatibilitySum(vector<vector<int>>& students, vector<vector<int>>& mentors) {
        int ret = 0;
        vector<vector<int>> temp(2, vector<int>(students.size(), 0));
        this->m = students.size();
        this->n = mentors[0].size();
        dfs(temp, ret, 0, students, mentors);
        return ret;
    }
    
private:
    void dfs(vector<vector<int>>& temp, int& ret, int start, vector<vector<int>>& students, vector<vector<int>>& mentors) {
        if (start == temp[0].size()) {
            ret = max(ret, calcVal(temp[0], students, mentors));
            temp.clear();
            return;
        }
        for (int i = 0; i < this->m; i++) {
            if (temp[1][i] == 0) {
                temp[1][i]++;
                temp[0][start] = i;
                dfs(temp, ret, start+1, students, mentors);
                temp[1][i]--;
            }
        }
    }

    int calcVal(vector<int>& temp, vector<vector<int>>& students, vector<vector<int>>& mentors) {
        int ret = 0;
        int tempA = 0;
        int tempB = 0;
        for (int i = 0; i < temp.size(); i++) {
            tempA = accumulate(students[i].begin(), students[i].end(), 0);
            tempB = accumulate(mentors[temp[i]].begin(), mentors[temp[i]].end(), 0);
            ret = ret + min(tempA, tempB) + min(students[i].size() - tempA, students[i].size() - tempB);
        }
        
        return ret;
    }
};