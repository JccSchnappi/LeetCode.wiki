class Solution {
public:
    int maxArea(vector<int>& height) {
        int left = 0;
        int right = height.size() - 1;

        int ret = (right - left) * std::min(height[left], height[right]);
        int temp;
        while (left < right) {
            temp = (right - left) * std::min(height[left], height[right]);
            if (temp > ret) {
                ret = temp;
            }
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        
        return ret;

    }

};