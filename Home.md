class Solution {
public:
    string simplifyPath(string path) {
        string ret;
        if (path.size() == 1) return string('/');

        int left = 0;
        int len = 1;
        string subpath;
        for (int i = 1; i < path.size(); i++) {
            if (path[i] == '/' && path[i-1] == '/') {
                left = i;
                continue;
            }
            len++;
            if (path[i] == '/') {
                // insert
                subpath = substr(path.begin() + left, len);
                if (subpath == ".") {
                    left = i;
                    len = 1;
                    continue;
                } else if (subpath == "..") {
                    // earse
                } else {
                    ret = ret + subpath;
                }
            }
        }

    }
};