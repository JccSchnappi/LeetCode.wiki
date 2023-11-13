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

        int ret = 0;
        int temp;
        int right_ind = max_ind;
        for (int left_ind = 0; left_ind < max_ind; left_ind++) {
            for (; right_ind < height.size(); right_ind++) {
                temp = (right_ind - left_ind) * std::min(height[right_ind], height[left_ind]);
                if (temp > ret) {
                    ret = temp;
                }
            }
        }
        return ret;

    }

};