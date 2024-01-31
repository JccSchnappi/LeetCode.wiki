/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
    int countNodes(TreeNode* root) {
        if (root == nullptr) return 0;
        int ret = 0;
        // inorder(root, ret);
        // return ret;
        height = 1;
        TreeNode* head = root;
        while(head->left != nullptr) {
            height++;
            head = head->left;
        }
        int count = 0;
        if (postorder(root, 1, count)) {
            // return count;
            return pow(2, height-1) - 1 + count;
        } else {
            
            return pow(2, height) - 1;
        }

    }
private:
    int height;
    int postorder(TreeNode* root, int curtHeight, int& count) {
        if (root == nullptr) {
            if (curtHeight == height) {
                return 1;
            } else {
                return -1;
            }
        }
        if (postorder(root->left, curtHeight+1, count)) return count;
        if (postorder(root->right, curtHeight+1, count)) return count;
        if (curtHeight == height) count++;
        return -1;
        
    }
    // void inorder(TreeNode* root, int& ret) {
    //     if (root == nullptr) return;
    //     inorder(root->left, ret);
    //     ret++;
    //     inorder(root->right, ret);
    // }
};