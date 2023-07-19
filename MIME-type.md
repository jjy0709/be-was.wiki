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
<br/>
<br/> 

### Types
- discrete: single file & medium
- multipart: document comprised of multiple component parts(have own individual MIME type) or encapsulate multiple files sent together in one transaction
<br/>
<br/> 

### Discrete types
`application`
- 다른 타입에 포함되지 않는 binary data; 어떤 방법으로 실행/해석되는 데이터 또는 사용하기 위해 특정한 application이나 application의 category가 필요한 이진 데이터
- ex)'application/octet-stream', 'application/pdf' 등등
<br/> 

`audio`
- 오디오나 음악 데이터
- ex)'audio/mpeg'
<br/>
`example`
- placeholder, 샘플 코드나 도큐 밖에서 사용 X
- subtype으로도 사용될 수 있음 ex) audio/example -> type이 placeholder, 실제 사용시 적절히 대체
<br/>
`font`
- Font/typeface
- ex) 'font/ttf', 'font/otf'
<br/>
`image`
- bitmap과 vector를 포함한 image or graphical data & animated versions
- ex) 'image/jpeg', 'image/png'
<br/>
`model`
- model data for 3D obj or scene
- ex) 'model/3mf'
<br/>
`text`
- Text-only data(human-readable, source code, textual data)
- ex) 'text/plain', 'text/csv', 'text/html'
<br/>
`video`
- Video data or files
- ex) 'video/mp4'

<br/>
<br/> 
### Multipart types
- 종종 다른 MIME type을 가진 여러 조각으로 나뉘어질 수 있는 도큐의 카테코리
- email에 사용 가능 -> 같은 전송의 여러 다양한 파일들을 나타냄
- `multipart/form-data`를 제외하면 POST method에 사용, `multipart/byteranges`: used with 206
<br/>
`message`
- message encapsulates other messages
- ex) 'message/rfc822', 'message/partial'
<br/>
`multipart`
- consists of multiple components may have different MIME types
- ex) 'multipart/form-data'


<br/>
참고문헌
- [https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

