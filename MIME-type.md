### MIME type(= media type, Multipurpose Internet Mail Extensions)
document, file, assortment of bytes의 특성과 포맷
<br/>
<br/> 
### Structure
- 보통 type과 subtype으로 구성 -> slash(/)로 분리(no whitespace btw)
  <br/> `type/subtype`
- type: general category, ex) video, text
- subtype: exact kind of data, ex) text: plain, html, calendar
- 항상 type & subtype 둘 다 가지고 있음
- parameter: optional, additional detail, ex) text: charset
  <br/> `type/subtype:parameter=value`



### Types
- discrete: single file & medium
- multipart: document comprised of multiple component parts(have own individual MIME type) or encapsulate multiple files sent together in one transaction



### Discrete types
`application`
- 다른 타입에 포함되지 않는 binary data; 어떤 방법으로 실행/해석되는 데이터 또는 사용하기 위해 특정한 application이나 application의 category가 필요한 이진 데이터
- ex)'application/octet-stream', 'application/pdf' 등등

`audio`


