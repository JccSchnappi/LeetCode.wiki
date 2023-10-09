
// 新的方法，参考大佬的二分查找，快速找到第k个元素
class Solution {
private:
    double binarySearch(int index, vector<int>& nums1, int start1, int end1, vector<int>& nums2, int start2, int end2) {
        int len1 = end1 - start1 + 1;
        int len2 = end2 - start2 + 1;

        // 确保nums1 短于 nums2
        if (len1 > len2) {
            return binarySearch(index, nums2, start2, end2, nums1, start1, end1);
        }

        // return condition
        if (len1 == 0) {
            return nums2.at(start2 + index - 1);
        }
        if (index == 1) {
            return min(nums1.at(start1), nums2.at(start2));
        }

        // common branch
        auto temp = index >> 1;
        int step1 = min(len1, temp);
        if (nums1.at(start1 + step1 - 1) <= nums2.at(start2 + temp - 1)) {
            return binarySearch(index - step1, nums1, start1 + step1, end1, nums2, start2, end2);
        } else {
            return binarySearch(index - temp, nums1, start1, end1, nums2, start2 + temp, end2);
        }

    }

public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {

        if (nums1.size() + nums2.size() == 1) {
            if (nums1.size() == 0) {
                return nums2.front();
            } else {
                return nums1.front();
            }
        }

        int index = ((nums1.size() + nums2.size()) >> 1) + 1;
        if ((nums1.size() + nums2.size()) % 2 == 1) {
            // odd
            return binarySearch(index, nums1, 0, nums1.size() - 1, nums2, 0, nums2.size() - 1);
        } else {
            // even
            return (binarySearch(index, nums1, 0, nums1.size() - 1, nums2, 0, nums2.size() - 1) + 
                binarySearch(index-1, nums1, 0, nums1.size() - 1, nums2, 0, nums2.size() - 1)) * 0.5;
        }
    };


};
