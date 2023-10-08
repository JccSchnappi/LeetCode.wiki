
class Solution {
private:
    void dp_func(double& ret, vector<int>& nums1, vector<int>& nums2) {
        if (nums1.size() + nums2.size() == 1) {
            if (nums1.size() == 0) {
                ret = nums2[0];
            } else {
                ret = nums1[0];
            }
            return;
        } else if (nums1.size() + nums2.size() == 2) {
            nums1.insert(nums1.end(), nums2.begin(), nums2.end());
            ret = double(nums1[0] + nums1[1]) / 2;
            return;
        }

        int nums1_max, nums1_min, nums2_max, nums2_min;

        if (nums1.size() > 0) {
            nums1_max = nums1.back();
        } else {
            nums1_max = -1e7;
        }
        if (nums2.size() > 0) {
            nums2_max = nums2.back();
        } else {
            nums2_max = -1e7;
        }
        if (nums2_max >= nums1_max) {
            nums2.pop_back();
        } else {
            nums1.pop_back();
        }

        if (nums1.size() > 0) {
            nums1_min = nums1.front();
        } else {
            nums1_min = 1e7;
        }
        if (nums2.size() > 0) {
            nums2_min = nums2.front();
        } else {
            nums2_min = 1e7;
        }
        if (nums2_min <= nums1_min) {
            nums2.erase(nums2.begin());
        } else {
            nums1.erase(nums1.begin());
        }

        dp_func(ret, nums1, nums2);


    }
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        double ret;
        dp_func(ret, nums1, nums2);
        return ret;
    };


};