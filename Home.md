dependencies : python3.4, flask, flask-sqlalchemy, py-redis

maintained by pyenv

---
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
  - 
- `parse_to_regex (jamo_tup: string & string list tuple)`
  -
- `word_insert (word: string)`
  -
- `word_candidate_insert (word: string)`
  -
- `word_candidate_move (word_id: int)`
  -
- `word_search_insert (word: string)`
  -
- `report (word_id: int, report_type: int, report_detail: string)`
  -
- `candidate_report, word_report`
  - 위와 같음 (candidate_word, word_search 테이블 구현에 따라 달라질 수 있으므로 일단 따로 빼놓음)

- `word_delete(word_id: int)`
  -
- `word_upvote, word_downvote(word_id)`
  -
- `word_view(word_id: int)`
  -
- `word_search(word_regex: string)`
  -
- `get_word(word_id_str: string)`
  -
- `tag_insert(word_id, tag)`
  -
- `tag_upvote, tag_downvote(word_id: int, tag: int)`
  -
- `tag_fetch(word_id: int, fetch_num: int)`
  -
- `update_fresh_rate()`
  -
- `elapse_time()`
  -
- `open_save_file(filename: string)`
  -