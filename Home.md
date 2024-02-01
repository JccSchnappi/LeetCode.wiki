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
    void flatten(TreeNode* root) {
        if (root == nullptr) return;
        auto ret = flattenPrivate(root);
        return;
    }

private:
    TreeNode* flattenPrivate(TreeNode* root) {
        // return back node of subTree;
        if (root == nullptr) return nullptr;
        if (root->left == nullptr && root->right == nullptr) return root;
        TreeNode* leftBack = flattenPrivate(root->left);
        TreeNode* rightBack = flattenPrivate(root->right);
        if (leftBack != nullptr) {
            TreeNode* temp = root->right;
            root->right= root->left;
            root->left = nullptr;
            leftBack->right = temp;
        }
        return rightBack;

    }
};    