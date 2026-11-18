# 인문데이터 수량분석 (2026학년도 2학기)

**교과목번호**: M2911.000200(001)  
**개설학과**: 서울대학교 인문대학 언어학과 (연계전공 인문데이터과학)  
**담당교수**: 박수민(mam3b@snu.ac.kr)

## 🎯 수업 목표

〈인문데이터 수량분석〉 강좌의 목표는 인문학 연구에서 사용하는 다양한 유형의 데이터를 처리하고 분석하는 방법을 익히는 것이다.

1. **R·tidyverse**: R과 tidyverse를 사용하여 데이터를 불러오고 정제·변형·시각화할 수 있다.
2. **인문학 데이터**: 텍스트, 네트워크, 시간, 공간, 이미지 등 다양한 유형의 인문학 데이터를 다룰 수 있다.
3. **사례 연구**: 데이터를 활용한 인문학 논문을 읽고 그 분석을 재현할 수 있다.

이 강좌는 컴퓨터나 코딩을 한 번도 배워본 적 없는 학생도 따라올 수 있도록 기초부터 차근차근 진행한다. **프로그래밍 경험이 전혀 없어도 괜찮다.** 

## 📚 교재 및 실습 자료

### 교재

- Arnold & Tilton. (2024). *Humanities Data in R: Exploring Networks, Geospatial Data, Images, and Text (Second Edition).* Springer.
  - 전자책 https://link.springer.com/book/10.1007/978-3-031-62566-4

### 실습 자료 (R 코드 + 데이터)

- Humanities Data in R https://humanitiesdata.org/

### R 실습 환경

- Posit Cloud https://posit.cloud

## 📅 강의 일정 및 수업 자료

|회차|날짜|주제|교재|자료|
|--|--|--|--|--|
|1강|2026-09-02(수)|강좌 소개: 인문데이터 수량분석이란 무엇인가|-|-|
|2강|2026-09-07(월)|R 프로그래밍: 환경 설정과 기본 문법|[HDR2e 1장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_1)|[슬라이드](./slides/02-20260907-r-programming.pdf)|
|3강|2026-09-09(수)|탐색적 자료 분석 (1): 데이터 시각화|[HDR2e 2장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_2)|[슬라이드](./slides/03-20260909-grammar-of-graphics.pdf)|
|4강|2026-09-14(월)|탐색적 자료 분석 (2): 데이터 변형|[HDR2e 3장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_3)|[슬라이드](./slides/04-20260914-organizing-data.pdf)|
|5강|2026-09-16(수)|탐색적 자료 분석 (3): 여러 표 다루기|[HDR2e 4장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_4)|[슬라이드](./slides/05-20260916-restructuring-data.pdf)|
|6강|2026-09-21(월)|데이터 수집|[HDR2e 5장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_5)|[슬라이드](./slides/06-20260921-collecting-data.pdf)|
|7강|2026-09-23(수)|행렬 대수|-|[슬라이드](./slides/07-20260923-matrix-algebra.pdf)|
|특강|2026-09-28(월)|LLM 튜토리얼|-|-|
|8강|2026-09-30(수)|텍스트 데이터|[HDR2e 6장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_6)|[슬라이드](./slides/08-20260930-textual-data.pdf)|
|특강|2026-10-07(수)|인문데이터과학 특강 (1) 문학 데이터(가제)|-|-|
|시험|2026-10-12(월)|중간고사|-|-|
|9강|2026-10-19(월)|네트워크 데이터|[HDR2e 7장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_7)|[슬라이드](./slides/09-20261019-network-data.pdf)|
|10강|2026-10-21(수)|네트워크 데이터 사례 연습|[논문(임동민 2023)](http://doi.org/10.22372/ijkh.2023.28.2.219)|[슬라이드](./slides/10-20261021-network-case-study.pdf)|
|11강|2026-10-26(월)|시계열 데이터|[HDR2e 8장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_8)|[슬라이드](./slides/11-20261026-temporal-data.pdf)|
|12강|2026-10-28(수)|시계열 데이터 사례 연습|[논문(심형준 2023)](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002987722)|[슬라이드](./slides/12-20261028-temporal-case-study.pdf)|
|13강|2026-11-02(월)|공간 데이터|[HDR2e 9장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_9)|[슬라이드](./slides/13-20261102-spatial-data.pdf)|
|14강|2026-11-04(수)|공간 데이터 사례 연습|[논문(권오영 2017)](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002239286)|[슬라이드](./slides/14-20261104-spatial-case-study.pdf)|
|15강|2026-11-09(월)|이미지 데이터|[HDR2e 10장](https://link.springer.com/chapter/10.1007/978-3-031-62566-4_10)|[슬라이드](./slides/15-20261109-image-data.pdf)|
|16강|2026-11-11(수)|이미지 데이터 사례 연습|[논문(유승희 외 2023)](https://doi.org/10.36345/kacst.2023.41.4.003)|[슬라이드](./slides/16-20261111-image-case-study.pdf)|
|시험|2026-11-16(월)|기말고사|-|-|
|특강|2026-11-18(수)|인문데이터과학 특강 (2) AI 시대 사회과학연구의 방법론적 확장: 도구적 활용을 넘어|-|-|
|발표|2026-11-25(수)|학생 논문 발제 및 튜토리얼 (1)|[논문(김미혜 2023)](https://doi.org/10.7318/KJFC/2023.38.1.26)|-|
|발표|2026-11-30(월)|학생 논문 발제 및 튜토리얼 (2)|[논문(최유식 2023)](https://doi.org/10.29349/JCHG.2023.35.3.135)|-|
|발표|2026-12-01(수)|학생 논문 발제 및 튜토리얼 (3)|[논문(이재연 2017)](https://doi.org/10.30760/inakos.2014..17.008)|-|

### 사례 연구

+ **네트워크 데이터**: 삼국시대 동아시아 국제 사회에서 외교 교섭에 참여한 주체로는 어떤 나라들이 있을까? 고구려·백제·신라 삼국은 교섭 네트워크에서 어떤 위치에 있었을까?
    - Lim, Dongmin. (2023). Exploring a New Methodology for Studying Korean Ancient History Using Network Analysis: Focusing on negotiation data from the Eastern Jin and Sixteen Kingdoms to the Song and Northern Wei period. *International Journal of Korean History,* 28(2), 219–258. http://doi.org/10.22372/ijkh.2023.28.2.219
+ **시계열 데이터**: 우리가 일상적으로 사용하는 ‘성지’와 ‘성지순례’는 언제부터 유행하기 시작한 말일까? 어떤 계기로 시작되어 어떻게 오늘날의 용례를 갖추게 되었을까?
    - 심형준. (2023). 〈성지 밈(聖地 meme) 소원 댓글의 유행과 온라인 종교문화상의 함의: ‘쿠키 닷컴’ 게시물 댓글 텍스트 분석을 중심으로〉. 《종교연구》 83(2), 287–324. https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002987722
+ **공간 데이터**: 고대 한반도에서 발견되는 유리구슬의 종류는 시간의 흐름에 따라 바뀌었다. 동북아시아 세계가 만난 동남아시아의 범위를 지도에 표시해서 확인해 보자.
    - 권오영. (2017). 〈韓半島에 輸入된 琉璃구슬의 變化過程과 經路: 初期鐵器~原三國期를 중심으로〉. 《호서고고학》 37, 38–69. https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002239286
+ **이미지 데이터**: 웹툰 섬네일의 색상 등 이미지로서의 특징이 인기에 미치는 영향을 확인해 보자.
    - 유승희·김호림·최진욱. (2023). 〈한국 웹툰 플랫폼의 섬네일 특징이 웹툰 선택에 미치는 영향: 이미지 분석을 적용하여〉. 《상품학연구》 41(4), 17–25. https://doi.org/10.36345/kacst.2023.41.4.003

### 학생 발제 논문

1. 김미혜. (2023). 〈조선왕조실록 텍스트 빈도 분석을 통한 조선시대 곡물에 관한 인식 특성 고찰〉. 《한국식생활문화학회지》 38(1), 26–37쪽. https://doi.org/10.7318/KJFC/2023.38.1.26
2. 최유식. (2023). 〈디지털 인문학으로 분석한 문화재 안내판의 분포와 어휘〉. 《문화역사지리》 35(3), 135–157쪽. https://doi.org/10.29349/JCHG.2023.35.3.135
3. 이재연. (2014). 〈작가, 매체, 네트워크 – 1920년대 소설계의 거시적 조망을 위한 시론〉. 《사이》 17, 국제한국문학문화학회, 257–301쪽. https://doi.org/10.30760/inakos.2014..17.008