## Reverse
头插法。特点是只需要 last 和 cur 两个。局部变量少。
巧妙的地方在于，last 同时作为跳转的 `tmp` 记录，`head` 在每次迭代都是当前的头。
```cpp
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef struct ListNode{
    int val;
    struct ListNode* next;
}ListNode;

ListNode*  list_insert(ListNode* head, int i){
    if(!head){
        head = (ListNode*)malloc(sizeof(ListNode));
        head->val = i;
        head->next = NULL;
        return head;
    }

    ListNode* cur = head;
    while(cur->next){
        cur = cur->next;
    }
	ListNode* new_node = (ListNode*)malloc(sizeof(ListNode));
	new_node->next = NULL;
	new_node->val = i;

	cur->next = new_node;

    return head;
}

ListNode* reverse(ListNode* head){
	ListNode* last = head;
	while(last->next){
		ListNode* cur = last->next;
		last->next = cur->next;
		cur->next = head;
		head = cur;
	}
	return head;
}

void print_list(ListNode* head){
    while(head){
        printf("%d ", head->val);
        head = head->next;
    }
    printf("\n");
}
int main(){
    ListNode* head =NULL;
    for(int i=1;i<=5;i++){
        head = list_insert(head, i);
    }

    print_list(head);

	head = 	reverse(head);

	print_list(head);

}
```