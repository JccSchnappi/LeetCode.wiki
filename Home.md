    int trap(vector<int>& height) {
        if (height.size() <= 2) {
            return 0;
        }
        int left = 0;
        int right = 1;
        int ret = 0;
        int temp = 0;
        while (right < height.size()) {
            if (height[left] > height[right]) {
                temp += height[left] - height[right];
            } else {
                ret += temp;
                temp = 0;
                left = right;
            }
            right++;
        }
        right--;
        if (temp != 0) {
            // 最后一个容器right 小于 left
            vector<int> mini_height(height.begin()+left, height.begin()+right);
            reverse(mini_height.begin(), mini_height.end());
            return ret + trap(mini_height);
        } else {
            return ret;
        }

    }