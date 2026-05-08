# 인스타 최강 인플루언서는 누구인가?

## 1. 프로젝트 개요
인스타그램 인플루언서 데이터를 활용해 팔로워 수, 평균 좋아요, 참여율, 영향력 점수를 비교하고,
브랜드 마케팅 관점에서 어떤 계정을 주목해야 하는지 분석했습니다.

## 프로젝트 폴더 구조
```text
project_01_instagram_influencer_analysis/
├── README.md
├── notebooks/
│   └── instagram_influencer_preprocessing_eda.ipynb
├── data/
│   └── processed/
│       └── insta_influencers_tableau_ready.csv
├── dashboard/
│   └── tableau_public_link.md
└── assets/
    └── dashboard_thumbnail.png
```

## 2. 분석 질문
1. 팔로워 수가 많으면 평균 좋아요도 많을까?
2. 팔로워 수가 많으면 영향력 점수도 높을까?
3. 팔로워 대비 실제 반응이 높은 계정은 누구인가?
4. 최강 인플루언서는 어떤 기준으로 정의해야 할까?

## 3. 데이터 설명
- 데이터: Top Instagram Influencers
- 행 개수: 200
- 주요 컬럼: rank, channel_info, influence_score, followers, avg_likes, 60_day_eng_rate, total_likes, country

## 4. 전처리 과정
- country 결측치를 None으로 대체
- k, m, b 단위 문자열을 숫자로 변환
- % 문자열을 소수형으로 변환
- engagement_rate 파생변수 생성
- Tableau용 구간 컬럼 생성

## 5. 주요 인사이트
1. 팔로워 수가 많아도 평균 좋아요가 낮은 계정이 존재했습니다.
2. 팔로워 수와 영향력 점수는 약한 양의 관계가 있지만 단독 기준으로는 부족했습니다.
3. 참여율 기준 상위 계정은 팔로워 수 기준 상위 계정과 다르게 나타났습니다.

## 6. Tableau Dashboard
- Tableau Public 링크:

## 7. 사용 기술
- Python
- Pandas
- Matplotlib
- Seaborn
- Tableau
- Tableau Public
- GitHub

## 8. 회고
이번 프로젝트를 통해 단순히 숫자를 비교하는 것이 아니라,
의사결정 기준에 따라 분석 결과가 달라질 수 있다는 점을 확인했습니다.

## 9. 관련 블로그
- [네이버 블로그 - 프로젝트 과정 및 상세 리뷰](https://blog.naver.com/kimsu0901)
