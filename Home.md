
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
        if (list1 == nullptr) {
            return list2;
        } else if (list2 == nullptr) {
            return list1;
        }

        // common cases
        if (list1->val > list2->val) {
            return mergeTwoLists(list2, list1);
        }

        ListNode* ret = list1;
        ret->next = mergeTwoLists(list1->next, list2);

        return ret;

    }
};