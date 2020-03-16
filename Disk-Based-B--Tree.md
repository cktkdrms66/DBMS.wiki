##### Disk Based B+ Tree

## 개요
    기존의 코드는 메모리상에서만 동작했지만 Disk Based B+ Tree는 디스크에 저장되있는 
    파일의 정보를 메모리상에 저장해 메모리상에서 읽어들어온 정보들을 수정하고, 
    바뀐 정보들을 다시 디스크에 쓴다. 이것이 바로 Disk Based B+ Tree인 것이다. 

## page_t의 구조체
    page는 총 4개로 구성된다. 모든 페이지는 크기가 4096바이트이고, 각 페이지 별로
    저장되는 정보들이 다르다. 그리고 union을 사용해 이 모든 페이지들의 정보를 담을 수 있는 
    page_t 구조체를 만들었다. union을 이용했기 때문에 이 4096바이트는 내 필요에 따라 
    헤더페이지로도 읽을 수 있고, 노드페이지로도 읽을 수있고, 프리페이지로도 읽을 수 있다.
    하지만 구조체 형식은 page_t 하나이기 때문에 함수는 페이지 종류별로 만들지 않아도 된다.


## file IO function

#    file_alloc_page()
        freepage들은 모두 headerpage를 시작으로 연결되어있다. (freepage는 다음 freepagenum을
        저장하고 있다.) 그 중 헤더가 가리키는 freepage. 즉 freepage 리스트 중 가장 첫번째 
        freepage의 pagenum_t를 리턴한다. 이제 그 frepage에 내가 원하는 정보들을 쓰게 된다.
        물론 첫번째 freepage 다음의 frepage가 첫번째 freepage가 되는 작업을 해주었다.
        (headerpage가 가리키고 있는 freepageNum이 두번째 freepageNum이 된다.)
        만약 freepage가 하나도 존재하지 않는다면 가장 마지막 pagenum + 1 을 리턴한다.

#    file_free_page(pagenum_t) 
        해당 page를 freepage로 바꾸는 함수이다. 해당 page를 freepage 리스트 중 가장 첫번째가 되도록
        한다. 물론 해당 page의 다음 freepage는 이전의 첫번째 freepage이다.

#    file_write_page(pagenum_t pageNum, page_t* dest)
        인자로 받는 pagenum에 해당하는 page(pageNum * 4096을 하면 해당 하는 page가 파일 바이트 중
        몇번째 바이트인지 알 수 있다.) 에 내가 메모리 상에서 써놓은 정보들 (dest에 써놓은 정보들)을 
        저장한다. 

#    fil_read_page(pagenum_t pageNum, page_t* srd)
        인자로 받는 pagenum에 해당하는 page(pageNum * 4096을 하면 해당 하는 page가 파일 바이트 중
        몇번째 바이트인지 알 수 있다.) 의 정보들을 메모리 상에 저장한다. (src에 저장한다.)


## API services

#    open_table(char* pathname)
        pathname이란 파일이 있다면 해당 파일을 open하고, 없다면 pathname이란 파일을 만들어주고,
        초기 headerpage도 만들어준다. 
        
#    db_find(int64_t key, char* ret_val)
        해당하는 find_leaf()를 통해 찾는다. 만약 해당하는 key를 가지고 있는 leaf가 없다면 -1를 반환하고,
        존재한다면 ret_val에 그 key에 해당하는 record가 가지고 있는 value를 저장하고 0을 리턴한다.

#    db_insert(int64_t key, char* value)
        만약 이미 그 key가 존재한다면 -1를 반환한다. 있다면 insert를 한다!!! 이때 rootpage가 없다면
        start_new_tree()가 실행된다. 이 함수는 새로운 root를 만들어주고, 해당 key와 value를 가진 레코드를
        만들어준 root에 넣어주는 역할을 해준다.  file_write_page로 해당 rootpageNum에 변화된 정보들을
        입력해준다. 만약 루트페이지가 존재한다면 저 key가 들어갈 곳을 db_find를 통해 찾고, 해당 리프에
        빈자리가 있는지 확인한다. 빈자리가 있다면 insert_into_leaf()를 통해 해당 record를 삽입하고, 끝이
        난다. 만약 빈자리가 없다면 insert_into_after_splitting()를 호출한다. 이때 호출된 인자에는 해당 
        페이지넘버와 메모리상의 정보들을 저장중인 page_t*가 들어간다. page_t 구조체는 자기 자신의
        페이지넘버를 가지고 있지 않음으로 몇번째 pagenum에 넣어줄지 인자에 넣어줄 필요가 있 
       다. file_write_page는 모든 변경이 끝날때 일어나도록 설계했다. 따라서 page_t*도 인자로 넣어줘야
       했다.
        
        void insert_into_leaf(pagenum_t insertNum, page_t * leaf, int64_t key, record * pointer)
            해당 키를 몇번째에 삽입할지를 찾고, 정렬해준다. 그리고 해당 record를 넣고, file_write_page를 
            통해 메모리 상에 입력된(page_t*에 입려된 정보들)을 정보들을 실제 디스크에 저장한다.

        void insert_into_leaf_after_splitting(pagenum_t insertNum, page_t * leaf, int64_t key, 
        record * pointer)            
            temp 배열에 기존 리프의 record들과 삽입할 record를 포함하여 담는다. 0번째부터 절반까지는
            기존 리프에 담고, 절반부터 마지막번째까지는 새로운 리프에 담는다. 새로운 리프의 pagenum은
            file_alloc_page를 통해 리턴된 값이며, 기존 리프과 새로운 리프의 변경사항을 file_write_page를 
            통해 디스크에 저장한다. split이 일어났으므로 새로운 리프의 첫번째 key를 인자로 받는
            insert_into_parent를 호출한다.

        void insert_into_parent(page_t * left, page_t * right, int64_t key, pagenum_t leftNum, pagenum_t 
        rightNum)
            스플릿이 일어났을때 호출되는 함수이다. file_read_page로 인자로 받는 page들의 parentpage를
            불러오고, 만약 page들의 parent가 없다면 insert_into_new_root를 호출한다. 만약 parent가 있고,
            해당 parent에 빈자리가 있다면 insert_into_node를 호출하고, 없다면 insert_into_node_
            after_splitting를 호출한다. 
        
        void insert_into_new_root(page_t * left, page_t * right, int64_t k_prime, pagenum_t leftNum, 
        pagenum_t rightNum)
            file_alloc_page를 호출하여 rootPageNum에 값을 담고, 새로운 root를 만든다. root에 key를 삽입
            하고, 인자로 받은 두 page_t*들을 자식으로 하고, 두 page_t*의 parent도 이 새로운 root로 바꿔준
            다. 이 바뀐 세 page_t*의 정보들을 file_write_page를 통해 실제 디스크에 각각 해당하는 pagenum
            에 입력한다. 물론 headerPage의 rootpagenum이 바뀌었음으로 이 변경사항 또한 file_write_page
            를 통해 입력한다.
        
        void insert_into_node(page_t * n, int right_index, int64_t key, page_t * right, pagenum_t rightNum)
            right_index를 기준으로 해당 페이지의 key들을 정렬한 후 key를 right_index에 삽입한다. right를
            인자로 넣은 이유는 n의 pagenum을 알기 위해서이다.
            바뀐 정보들을 file_write_page를 통해 실제 디스크에 저장한다.

       void insert_into_node_after_splitting(page_t * old_node, int right_index, int64_t key, page_t * right, 
       pagenum_t rightNum)
                temp 배열에 기존 노드의 key와 pagenumber를 저장하는 pageArr의 값들과 삽입할 key와 
                rightNum을 포함하여 담는다. file_alloc_page로 새로운 노드를 만든 후, temp의 0부터 절반까지
                는 기존 노드에 절반+1부터 끝까지는 새로운 노드에 담는다. 새로운 노드의 자식들은 
                file_read_page를 통해 불러온 다음 자식들의 parent를 새로운 노드로 바꾼 후, 이 바뀐 정보들을
                file_write_page를 통해 실제 디스크에 저장한다. 그리고 변경된 기존 노드와 새로운 노드의 
                정보들을 file_write_page를 통해 실제 디스크에 저장한다. 그리고 insert_into_parent()를
                호출한다. 이때 인자로 주는 k_prime은 기존노드와 새로운 노드를 가르는 기준이 되는 key가
                된다. 이러한 점때문에 leaf의 split때와는 달리 둘 노드과 가지고 있는 key중 하나가 위로 올라
                간다. 

#     int db_delete(int64_t key)
        db_find를 통해 해당하는 key가 없다면 -1를 반환하고, 있다면 delete_entry를 호출하고, 0을 반환하다.
        
        void delete_entry(pagenum_t cNum, page_t* c, int64_t key)
            void remove_entry_from_node를 호출해 page의 해당 key를 지운다. 지운 후, key개수가 0보다
            많으면 바로 끝내고, 0이 되면 이제 해당 page 왼쪽 page(neighbor page)의 상황을 본다. (만약 해당 
            page가 가장 왼쪽에 위치한다면, neighbor page는 해당 page의 오른쪽 page가 된다.)
            만약 neighbor page가 min_keys보다 많으면 redistribute_nodes를 호출해 재분배가 일어나고,
            min_keys보다 적거나 같다면 즉, 재분배가 불가능하다면 coalesce_nodes를 호출해 병합이 일어난
            다. 여기서 min_keys는 비플트리를 만족하는 최소 가져야할 개수를 의미한다.
            기존 비플트리와는 달리 해당 page의 키 개수가 0이 될 때까지 재분배도 병합도 일어나지 않는
            다. 0이 되면 그때서야 옆의 상황을 보고 재분배를 할지 병합을 할지 정해진다. (delayed merge) 
        
        void remove_entry_from_node(pagenum_t nNum, page_t* n, int64_t key)
            해당 page의 해당 key를 지운다. 변경사항을 file_write_page를 통해 실제 디스크에 저장한다.
  
        void adjust_root(pagenum_t cNum, page_t* c)
            지웠을 때 해당 page의 키 개수가 0이 되고, 해당 page가 root일때 이 함수가 호출된다. 리프라면
            해당 page를 file_free_page를 통해 freepage로 만들고, 리프가 아니라면 해당 page의 첫번째 
            자식을 root로 만들고 변경사항을 file_write_page를 통해 실제 디스크에 저장한다.

        void coalesce_nodes(pagenum_t nNum, pagenum_t neighborNum, page_t * n, page_t * neighbor, int  
        neighbor_index, int64_t k_prime)
            지웠을 때 해당 page의 키 개수가 0이 되고, neighbor page도 재분배를 해줄 상황이 아닐때 호출
            된다. 먼저 리프일 때의 상황을 보자.
            (만약 leftmost인 상황이라면 오른쪽 리프에 있는 모든 키값들을 왼쪽 리프로 넘겨준다. )
            오른쪽의 리프를 file_free_page를 통해 freepage로 만들어주고, parent의 k_prime을 삭제하기 위해
            delete_entry를 호출한다.

            리프가 아닐때의 상황을 보자.
                leftmost 상황이 아닐때(오른쪽의 키 개수가 0일때)
                    두 page를 분기해주는 parent의 k_prime을 왼쪽 page 맨 끝에 삽입한다. 그리고, 오른쪽 page
                    의 첫번째 자식 page를 왼쪽 page 맨 끝에 연결해주고, 자식 또한 왼쪽 page를 가리키게 한다.
                    최종적으로 오른쪽 page는 아무 정보도 남아있지 않으므로 file_free_page를 통해 freepage로
                    만들어준다. 이상 변경된 모든 사항을 file_write_page를 통해 실제 디스크에 저장하고, 
                    parent의 k_prime을 삭제하기 위해 delete_entry를 호출한다. 
                leftmost 상황일때 (왼쪽의 키 개수가 0일때)
                    두 page를 분기해주는 parent의 k_prime을 왼쪽 page 맨 처음에 삽입한다. 그리고, 오른쪽
                    page의 모든 key들과 자식들을 왼쪽 page의 1번째부터 끝까지 담는다. 자식 또한 왼쪽 page
                    를 가리키게 한다. 최종적으로 오른쪽 page는 아무 정보도 남아있지 않으므로 freepage로 
                    만들어준다. 이상 변경된 모든 사항을 file_write_page를 통해 실제 디시크에 저장하고,
                    parent의 k_prime을 삭제하기 위해 delete_entry를 호출한다. 

        void redistribute_nodes(pagenum_t nNum, pagenum_t neighborNum, page_t * n, page_t * neighbor, 
        int neighbor_index, int k_prime_index)
            해당 page의 키 개수가 0이 되고, neighbor page가 min_keys보다 클 때 호출된다. 만약 리프일때
            라면, neighbor page의 키 개수가 min_keys가 될때까지 뒤에서부터 쭈욱 해당 page에 넣어준다.
            parent의 k_prime은 오른쪽 리프의 0번째 key값이 된다. leftmost상황이라면 오른쪽 리프의 0번째
            부터 neighbor page의 키 개수가 min_keys가 될때까지 앞에서부터 쭈욱 해당 page에 넣어준다.
            오른쪽 리프의 정렬은 당연히 해주고, parent의 k_prime은 오른쪽 리프의 0번째 key값이 된다.
            변경된 모든 사항을 file_write_page를 통해 실제 디스크에 저장한다.
 
            리프가 아닐때의 상황을 보자.
                leftmonst가 아닐때 (오른쪽의 키 개수가 0일때)
                    왼쪽의 page의 키 개수가 min_keys가 될 때까지 뒤에서부터 쭈욱 자식들과 키들을 오른쪽 
                    page에 삽입한다. 이때 주의해야될 점은 왼쪽 page의 키 중 min_keys번째는 삽입하면 안된다 
                    는 것이다. parent의 k_prime은 오른쪽 page 가장 맨 끝에 삽입된다. 원래 오른쪽 page가 가지 
                    고 있었던 첫번째 자식은 맨 끝 자식이 되고, 오른쪽 page에 삽입된 자식들이 오른쪽 page를 
                    가리키도록 만든다. 왼쪽 page의 키 중 min_key번째 키는 parent의 k_prime이 된다. 변경된 모 
                    든 사항을 file_write_page를 통해 실제 디스크에 저장한다.
                leftmost일때 (왼쪽의 키 개수가 0일때)
                    먼저 parent의 k_prime을 왼쪽 page 0번째에 넣는다. 이후 오른쪽 page의 키 개수가 min_key
                    가 될 때까지 자식들과 키들을 왼쪽 page에 삽입한다. 이때 주의해야될 점은 오른쪽 page의 
                    키 중 원래 키 개수 - min_keys - 1번째(the key)는 삽입하면 안된다는 것이다. parent의 
                    k_prime은 바로 그 키(the key)가 된다. 이후 삽입된 자식들이 왼쪽 page를 가리키게 하고,
                    변경된 모든 사항을 file_write_page를 통해 실제 디스크에 저장한다.