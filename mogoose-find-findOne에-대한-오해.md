### find와 findOne의 결과값으로 not연산자를 사용해서 조건문을 만들었을 때 내 생각과 다르게 동작함 


원인은 `![] = true`로 잘못알고 있었다.

find를 사용해서 데이터를 찾지 못했을 때 빈배열을 반환  
findOne을 사용해서 데이터를 찾지 못했을 때 null을 반환

`![] = false`  
`!null = true`


