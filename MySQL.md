# Charset
DB 생성할 때 설정할 수 있는 charset에 대해 정리한다.

charset 은 Encoding 방식에 대해 설정한다.

- UTF-8: 문자당 1~4 바이트 사용, (utf8_mb4는 4바이트이며 무려 이모지를 저장 할 수 있음, + 알쓸신잡 전세계 문자 다 합해도 3바이트가 안되서 3mb 설정도 가능..)
- UTF-32: 문자당 4바이트 사용 
- EUC-KR: 다국어 안될수도...


# Collation
문자셋을 어떻게 정렬할지 결정하는 알고리즘, LIKE, ORDERBY 성능을 위해서 알아놓아야한다.

- 대소문자 구분 여부('A' 와 'a')
- 악센트( 'O' 와 'Ò' )
- Locale-specific rules (e.g. 'A' vs. 'Å' vs. 'AA' in Danish and Norwegian)
- Numeric characters (e.g. '2' vs. 'ⅱ')
- Punctuation (e.g. 'blackbird' vs. 'black-bird')

- utf8_bin (utf8mb4_bin) : 바이너리 저장값그대로 저장 (A[41] -> B[42] -> a[61] -> b[62])
- utf8_general_ci : 라틴계열 문자를 사람의 인식에 맞게 정렬 (A -> a -> B -> b)
- utf8_unicode_ci : general_ci 보다 더 사람에 맞게 정렬(일반적인 언어는 general과 같음) 특수문자 정렬의 순서가 변경됨.