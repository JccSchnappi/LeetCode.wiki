
class Solution {
public:
    int maxArea(vector<int>& height) {
        // find max
        int max_ind = 0;
        for (auto i = 0; i < height.size(); i++) {
            if (height[i] > height[max_ind]) {
                max_ind = i;
            }
        }

        int left = 0;
        for (auto i = 0; i < max_ind; i++) {
            if ((max_ind - i) * height[i] > left) {
                left = (max_ind - i) * height[i];
            }
        }

        int right = 0;
        for (auto i = max_ind; i < height.size(); i++) {
            if ((i - max_ind) * height[i] > right) {
                right = (i - max_ind) * height[i];
            }
        }

        return std::max(right, left);

    }

};