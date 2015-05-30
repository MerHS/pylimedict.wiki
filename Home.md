dependencies : python3.4, flask, flask-sqlalchemy, py-redis

maintained by pyenv

---
###python 공부하기 
https://wikidocs.net/1 

1시간이면 알 수 있는 파이썬 핵심

https://docs.python.org/3.4/index.html

파이썬 요소 

###**Maintaining MySQL DB**
`mysql -u lime -p`를 치시고 비밀번호를 치시면 됩니다.

비밀번호는 서버관리자에게 문의하세요.

커맨드라인에 `use lime;`을 치고 `show tables;`를 치면 현재 테이블 목록이 나옵니다.

값 확인은 SQL문을 그대로 치시면 나옵니다.

`models.py`의 변환으로 스키마가 바뀌었을 때 migration은 프로젝트 루트폴더에서

`python3 db_migrate.py db migrate`

`python3 db_migrate.py db upgrade`를 치면 됩니다.

망했을때는 `python3 db_migrate.py db downgrade`를 치시면 다운그레이드가 됩니다.

(pip나 pyenv등으로 python3에서 위에 적힌 dependency가 전부 깔려있어야 합니다. 저기 안적힌 라이브러리도 있을지도 모르니 문제 생기면 서버관리자에게 문의해주세요)
###**Maintaining Redis Server**
쉘에 `redis-cli ping`을 쳤을 때 `PONG`이 나오면 작동중입니다.

작동이 안될 시 서버관리자에게 문의하세요.

값 확인은 `redis-cli`를 치고 redis 커맨드를 치시면 됩니다.

자세한 커맨드는 http://redis.io/commands에서 확인 바랍니다.

###**Models.py**

- `parse_char (c: char)`
  - 한글 완성형 한글자를 `JAMOTABLE`에 의해 변환된 3개의 문자로 바꾼다.
  - ex: `parse_char('가') == '0AV'`, `parse_char('쀍') == 'gRm'`

- `parse_string (s: string)`
  - 한글 문자열을 parse_char에 의해 변환된 문자열로 바꾼다.
  - ex: `parse_string('같음') == '0Ab7I4'`

- `parse_jlist (lst: string list)`
  - 아래의 jamo_tup안의 튜플 안에 있는 리스트 하나를 정규표현식 형태로 치환하는데 쓰인다 (따로 이 함수를 쓸 일은 없을것)

- `parse_to_regex (jamo_tup: (string & string list tuple) list)`
  - 검색하고자 하는 단어를 글자 단위로 나워서 리스트형태로 표현한 검색어를 정규표현식 형태로 바꾼다.
  - 리스트 안의 한 항목이 글자 하나를 의미한다.
  - 한 항목이 '*'면 0개 이상의 임의의 단어(리스트 맨앞, 맨 뒤에 쓰인다.), '?'면 1개의 글자를 의미한다.
  - (ex: `parse_to_regex(['*', '?', '?'])` = 2글자 이상의 임의의 단어)
  - 저 2개 이외는 항목 3개짜리 tuple을 넣으며, tuple안의 각 항목은 리스트 형태이다. tuple의 항목은 앞부터 순서대로 초성, 중성, 종성을 의미한다.
  - tuple안의 리스트에는 원하는 글자를 전부 넣는다. '*'이면 빈 공간을 포함한 임의의 자, 'X'는 빈 공간을 의미하며 나머지는 자,모음을 그대로 넣으면 된다.
  - (ex: `parse_to_regex(['?', (['ㄱ','ㄴ'],['ㅏ'], ['X']), (['ㄷ'],['ㅐ','ㅏ'],['*']), '*'])`에는 '성가대', '가나다라', '참가단체' 등이 들어간다)

- `word_insert (word: string)`
  - 단어 하나를 입력하면 word_all에 추가한다. 일반적으로 초기 사전데이터 입력은 word_search_insert를 쓰면 된다.

- `word_candidate_insert (word: string)`
  - redis와 word_candidate 테이블에 word를 추가한다. (word_all에 자동으로 같이 추가)

- `word_candidate_move (word_id: int)`
  - 추천을 적절히 많이 받으면 word_candidate에서 word_search와 word_rank에 word를 등록하고 word_id의 id를 가진 word를 삭제한다.
  - trigger등으로 대치 가능한지 찾아보면 좋을 듯.

- `word_search_insert (word: string)`
  - redis, word_search, word_rank등에 word를 등록한다. 기본적으로 사전데이터 같은 것은 이것으로 추가해서 바로 검색되게 해야할 것이다.
  - 여러개의 커밋으로 나누어져있는데 하나가 빠꾸난다고 앞에 것이 롤백되지 않으므로 이 부분 수정해야할 듯

- `report (word_id: int, report_type: int, report_detail: string)`
  - 한 word_id에 대해 신고를 날린다. report_type은 report_class에 있는 신고 종류(report_name)와 연결된다. report_detail은 유저가 제출한 신고 내용이다. 

- `candidate_report, word_report`
  - 위와 같음 (candidate_word, word_search 테이블 구현에 따라 달라질 수 있으므로 일단 따로 빼놓음)

- `word_delete(word_id: int)`
  - 한 word_id를 제거한다. 현재 word_all에서의 word_id와 redis에서 word_string과 연결된 캐시데이터만을 제거한다.
  - mysql에서는 delete cascade가 적용되어 있지만 redis에서 sorted set안에 있는 id를 제거하지 않고 있다. 수정 필요. 

- `word_upvote, word_downvote(word_id)`
  - 한 word_id에 대해 word_rank와 rank_log 테이블에서 rank_good, rank_bad값을 각각 1 올린다.
  - 현재 word_rank에서 해당값을 1 올리면 자동으로 rank_log의 해당 값이 올라가도록 되어있지 않고 두 값을 각각 올리는 쿼리들을 돌린다. 수정 가능하면 하면 좋을듯.

- `word_view(word_id: int)`
  - 위와 상동 (viewed값을 1 올림)

- `word_search(word_regex: string)`
  - 검색에 들어가는 regex값을 집어넣으면 해당 regex에 맞는 검색 결과가 리스트로 나온다.
  - 현재는 프린트만 하고 리스트로 반환을 안하니 이 부분 수정 바람
  - fetchmany(10)으로 10개 값을 받아오도록 했는데 이 부분을 n개를 가져오던지 n부터 m개 까지를 받아오도록 하던지 하는 식으로 게시판 검색결과와 비슷하게 받아올 수 있는 방법으로 수정해야할 듯

- `get_word(word_id_str: string)`
  - word_id를 넣어주면 그에 맞는 word_string이 나온다. (redis로 구현되어 있으므로 빠르다. 가급적 이쪽을 사용)
  - 넣어주는 값은 int값이 아닌 word_id를 string으로 변환시킨 값으로 `str(253)`같은 형태로 넣어주면 된다. 

- `get_word_data(word_id: int)`
  - word_id를 넣으면 word_rank 테이블로부터 그에 맞는 값들(dict형식)이 나온다.
  - 'word_id', 'word_string', 'rank_good', 'rank_bad', 'viewed', 'fresh_rate'값이 들어있음

- `tag_insert(word_id: int, tag: int)`
  - 한 word_id에 새로 tag를 넣어준다. (tag가 없을때만)
  - tag의 값은 그 태그에 연결된 word_id이다. (word_string이 아님)

- `tag_upvote, tag_downvote(word_id: int, tag: int)`
  - word_upvote, word_downvote와 비슷. tag에 대해 추천, 비추천을 날린다.

- `tag_fetch(word_id: int, fetch_num: int)`
  - 한 word_id에 대해 그에 연결된 태그를 fetch_num갯수만큼 리스트 형태로 받아온다. 받아오는 값은 추천수 순서로 정렬되어있이다.

- `update_fresh_rate()`
  - rank_log 테이블 안의 값에 따라 word_rank 안의 fresh_rate값을 업데이트한다.
  - 공식은 중간보고서에 적혀있으며, 대략 30분~1시간 주기로 실행되게 만들면 좋을 듯

- `elapse_time()`
  - rank_log안의 로그의 날짜 수를 전부 1씩 올린다. 날짜가 지날수록 신선도가 줄어드는 것을 반영한 것.
  - 구현에 문제가 있는데 이슈에 올렸으므로 그거 참고
  - 하루 주기로 실행되게 해야함.

- `open_save_file(filename: string)`
  - 사전데이터를 읽어온다. www.kinetc.net:5000/read_data에 들어가서 app/static 폴더에 있는 csv파일의 이름(확장자 제외)을 입력하면 그 안에 있는 단어들을 파싱해서 redis와 mysql db에 저장하는 작업을 수행한다. 