class Solution {
public:
    string simplifyPath(string path) {
        string ret;
        if (path.size() == 1) return string{'/'};


        if (path.back() != '/') path.push_back('/');

        int left = 0;
        int len = 1;
        string subpath;
        for (int i = 1; i < path.size(); i++) {
            if (path[i] == '/' && path[i-1] == '/') {
                left = i;
                continue;
            }
            
            if (path[i] == '/') {
                // insert
                subpath = path.substr(left, len);
                if (subpath == "/.") {
                    left = i;
                    len = 1;
                    continue;
                } else if (subpath == "/..") {
                    // earse

                    while (ret.size() > 1 && ret.back() != '/') {
                        ret.pop_back();
                    }
                    if (ret.size() >= 1) {
                        ret.pop_back();
                    }
                    left = i;
                    len = 1;
                    continue;
                } else {
                    ret = ret + subpath;
                    left = i;
                    len = 1;
                    continue;
                }
            }
            len++;
        }
        if (ret.size() == 0) ret.push_back('/');
        return ret;

    }
};