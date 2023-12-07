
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

        for (int i = 0; i < this->m; i++) {
            for (int j = 0; j < this->n; j++) {
                ret = ret + ((students[i][j] == mentors[temp[i]][j]) ? 1 : 0);
            }
            
        }
        
        return ret;
    }
};