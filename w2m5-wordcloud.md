## Wordcloud 작동 방법
1. Text document: 단일한 text line  
2. Process text: 텍스트 소문자화, 단어 기반 토큰화(`'` 포함), 숫자 제거, 최소 단어 길이 필터, stop word 제거  
3. Frequency: 각 단어의 빈도를 얻고, `{word: frequency}` 형태의 딕셔너리로 반환  
4. Draw: 빈도가 높은 단어 순으로, 글자 크기를 빈도 비율로 줄여나가고, 90% 확률로 가로, 10% 확률로 세로로 배치하고 탐색 루프 내에서 가능한 자리를 찾는다 (못 찾을 시 방향 회전)  

Ref: [GitHub](https://github.com/amueller/word_cloud)

## Predicting Election Results
### 요약
micro blogs에서 sentimental analysis를 통해 사용자들이 드러내지 않은 정치 성향을 파악해 선거 결과를 예측한다.  
twitter data에서 contestants에 대한 sentiment를 분석 → 15-fold SVM의 결과로 94.2%의 precision 달성  
survey, exit poll보다 정확했으며, social media data가 더 정확할 수 있다. 일반 선거에 국한하지 않고 다양한 주체와 분야로 확대할 것이다.

### 소감
소셜 미디어에서는 사용자들이 보다 자유롭게 의견을 표현하는 경향이 있어 더 진실성 있는 데이터가 될 수 있다고 느꼈다.  
특히 대규모 데이터를 실시간으로 분석할 수 있다는 점은 큰 장점이다.  
다만 sentiment analysis 모델의 정확도에 의존하기 때문에 성능에 대한 검증이 중요할 것이다.  
또한, 트위터를 사용하지 않는 사람들도 있기 때문에, 보다 일반화 가능한 소셜 미디어 플랫폼을 활용하면 좋을 것 같다.

Ref: [Predicting Election Results from Twitter Using Machine Learning Algorithms](https://www.researchgate.net/publication/343310126_Predicting_Election_Results_from_Twitter_Using_Machine_Learning_Algorithms)  
