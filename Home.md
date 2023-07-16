
class Solution {
public:
    bool isValid(string s) {
        std::stack<char> temp;
        if (s[0] == ')' || s[0] == ']' || s[0] == '}') {
            return false;
        }

        for (auto ch : s) {
            if (ch == '(' || ch == '[' || ch == '{') {
                temp.push(ch);
            } else if (ch == ')') {
                if (temp.top() == '(') {
                    temp.pop();
                } else {
                    return false;
                }
            } else if (ch == ']') {
                if (temp.top() == '[') {
                    temp.pop();
                } else {
                    return false;
                }
            } else if (ch == '}') {
                if (temp.top() == '{') {
                    temp.pop();
                } else {
                    return false;
                }
            } else {
                return false;
            }
        }
        if (temp.size() == 0) {
            return true;
        } else {
            return false;
        }
    }
};
