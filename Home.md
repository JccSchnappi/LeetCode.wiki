
class Solution {

public:
    Node* copyRandomList(Node* head) {
        if (head == nullptr) return nullptr;

        Node* ret = new Node(head->val);
        Node* temp = ret;
        unordered_map<int, Node*> hash;
        while (head != nullptr) {
            Node* next;
            Node* rand_ptr;
            if (head->next != nullptr) {
                if (hash.count(head->next->val) == 0) {
                    next = new Node(head->next->val);
                    hash.insert(make_pair(next->val, next));
                } else {
                    next = hash[head->next->val];
                }
                temp->next = next;
            }
            
            if (head->random != nullptr) {
                if (hash.count(head->random->val) == 0) {
                    rand_ptr = new Node(head->random->val);
                    hash.insert(make_pair(rand_ptr->val, rand_ptr));
                } else {
                    rand_ptr = hash[head->random->val];
                }
                temp->random = rand_ptr;
            }

            head = head->next;
            temp = next;
        }

        return ret;

    }
};
