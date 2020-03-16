# 버퍼 추가한 비플트리

    기존 disk based 비플트리는 insert나 delete를 수행할 때 디스크에서 필요한 페이지들의 
    정보들을 메모리에 담은 다음, 메모리 상에서 정보를 수정한 다음 바로 변경된 정보들을
    디스크에 반영하였다. 이때 디스크 IO가 매번 여러번 일어나므로 속도는 느려질 수 밖에
    없다. 그래서 버퍼라는 개념을 추가하여 이런 문제를 해결하였다. 

# 버퍼(buf_read_page)
    디스크 IO를 줄이기 위해 도입된 것이 버퍼이다. insert나 delete를 수행할 때 먼저 버퍼를
    linear search로 탐색하여 변경하고자 하는 해당 테이블의 페이지가 있는지 찾는다.
    만약 존재하지 않는다면 그때 비로소 디스크에서 페이지를 불러와 버퍼에 저장한다.
    그리고 버퍼에서 해당 페이지의 내용을 수정한다. 변경된 버퍼의 내용을 바로 디스크에 
    집어넣지 않는다. 이것이 핵심이다. 아직 변경된 정보들은 디스크에 반영되지 않았다.
    반영되는 시점은 모든 버퍼가 가득찼고, pin이 꽂혀있지 않을때 victim 대상이 되었을 때
    뿐이다. victim이 되기 전까지는 계속 버퍼에 올려져있고, 따라서 이후 해당 페이지가
    필요할 때 디스크로 가지 않고, 버퍼에서 찾을 수 있기 때문에 디스크 IO 개수를 줄일 수
    있다. 이후 close_table이나 shutdown_db를 통해 테이블을 닫았을 때 비로소 모든 버퍼의
    내용들이 디스크에 반영되는 작업을 수행하게 된다.  직접 버퍼의 내용을 바꾸기 때문에
    buf_write_page를 따로 만들지 않았다.

# bufArr 과 LRU 링크드 리스트
    전역 변수 배열 bufArr이 버퍼 역할을 수행한다. buf_read_page를 통해 디스크의 페이지
    정보들이 이 배열에 저장되고, LRUheader가 bufArr 중 적절한 frame을 가리키고 있다.
    frame에는 next와 prev를 통해 bufArr중 적절한 frame을 가리키고 있다.

# LRU 정책
    버퍼에서 victim이 되는 정책을 LRU를 따랐다.  LRUheader를 만들고, 버퍼의 frame들을 
    더블 링크드 리스트 형태로 연결한다. frame을 읽을 때마다 해당 frame을 LRU 링크드 
    리스트의 가장 뒤로 가게 한다. 이후 버퍼가 가득찼을 때 디스크로 내릴 frame를 찾아야
    하는데 그 대상은 LRU 링크드 리스트 중 가장 앞에 있는 frame이 된다. 만약 그 frame이
    핀이 꽂혀있다면 그 다음 frame이 대상이 되고, 그 대상 역시 핀이 꽂혀있다면 계속 
     핀이 안 꽂혀있는 frame을 찾을 때까지 계속 다음 frame을 찾는다. 

# open_table
    이번 버전은 여러 테이블을 열어 원하는 테이블에 대해 insert나 delete, find을 수행할 수
    있도록 제작되었다. open_table을 통해 해당 파일을 열고, 해당 파일 디스크립터를 전역
    변수 배열 fdArr에 저장한다. 해당 파일의 이름도 charArr에 저장한다. 둘의 인덱스는 같다.
    해당 인덱스 + 1 이 테이블의 id가 된다. 이후 또 다른 파일도 같은 방식으로 동작한다.
    만약 어떤 파일이 close_table로 close된다면 fdArr에서 해당 fd를 빼준다. 이후 똑같은
    파일이 다시 열린다면 먼저 charArr에서 해당 파일이랑 이름이 똑같은지 탐색하고, 
    있다면 해당 인덱스 + 1이 해당 파일의 table id가 된다. 물론 fdArr에도 fd를 삽입한다.

        예) 초기에 "chasanggod.dat"라는 파일을 열면 해당 fd가 fdArr[0]에 저장되고,
        charArr[0]에 파일 이름이 저장된다. 그리고 table_id는 0 + 1 = 1이 된다.
        이후 "new_file.dat" 파일을 연다. fd가 fdArr[1]에 저장되고, charArr[1]에 이름이 
        저장된다. table id는 2가 된다. 그리고 "chasanggod.dat"을 닫았다. fdArr[0]의 값은
        0이 된다. 이후 다시 "chasanggod.dat"을 연다. 먼저 charArr에서 같은 이름이 있는지
        탐색한다. charArr[0]에서 같은 이름임을 확인했다. 그럼 fdArr[0]에 해당 fd가 저장되고
        0 + 1 = 1 의 table_id를 획득한다. 즉, 열고 닫더라도 table id는 유지된다.

# close_table
    버퍼 배열을 탐색하면서 해당 table_id를 가진 frame의 정보들을 모두 해당 table id를 가진
    파일에 반영하고, 이후 해당 frame의 정보들을 모두 지우고, LRU 링크드 리스트도 연결을 
    바꿔준다. 

# shutdown_db
    close_table을 table id 1부터 10까지 수행한다. 만약 해당 table id를 가진 frame이 없다면
    스킵한다. 

# init_db
    버퍼 배열을 초기화하고, LRUheader의 내용을 초기화한다.

# buf_alloc_page
    기존 file_alloc_page는 더이상 쓰이지 않는다. file_alloc_page의 역할을 이 함수가 해준다.
    다만 디스크에 바로 반영되는 것이 아닌 버퍼에 반영이 된다.

# buf_free_page
    기존 file_free_page는 더이상 쓰이지 않는다. file_free_page의 역할을 이 함수가 해준다.
    다만 디스크에 바로 반영되는 것이 아닌 버퍼에 반영이 된다.