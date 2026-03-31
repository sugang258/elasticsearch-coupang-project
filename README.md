# 🛒 Elasticsearch와 SpringBoot를 이용한 쿠팡 검색 기능 구현
## :white_check_mark: 요구 사항
### 1. 검색 기능
- [ ] 검색을 했을 때 `상품명`, `상품 설명`, `카테고리명`을 기반으로 관련된 상품을 검색해야 한다.
- [ ] **상품명 : 상품 설명 : 카테고리명**의 score 가중치를 **3 : 1 : 2**로 설정하기
- [ ] 대소문자 구분없이 검색할 수 있어야 한다.
- [ ] 단어의 순서에 상관없이 검색할 수 있어야 한다.
- ex) `삼성 노트북` → `노트북 삼성` 검색 가능해야 함

```
samsung, 삼성
apple, 애플
노트북, 랩탑, 컴퓨터, computer, laptop, notebook
전화기, 휴대폰, 핸드폰, 스마트폰, 휴대전화, phone, smartphone, mobile phone, cell phone
아이폰, iphone
맥북, 맥, macbook, mac
```
- [ ] 상품 설명에 HTML 태그가 섞여서 저장되어 있는데, 검색할 때는 HTML 태그로 검색되지 않아야 한다.
- [ ] 한글, 영어 둘 다 검색이 잘 돼야 한다.
- [ ] 상품명에 대해서는 아래 값을 동의어로 인식할 수 있어야 한다.
- [ ] 카테고리, 가격으로 필터링을 할 수 있어야 한다.
- 특정 카테고리 내에서만 검색할 수 있어야 한다.
- 특정 가격 범위 내에서만 검색할 수 있어야 한다.
- [ ] 되도록이면 검색 결과 중 평점이 **4.0 이상**인 상품을 상위에 노출시킬 수 있도록 한다.
- [ ] 검색어에 어느 정도 오타가 있더라도 유사한 상품을 조회할 수 있어야 한다.
- ex) `samsung notebook` → `simsung notebook` 검색 가능해야 함
- [ ] 상품명에서 일치하는 검색 키워드는 하이라이팅 처리(`<b></b>`)를 해야 한다.
- [ ] 상품이 **5개씩 조회되도록 페이지네이션** 해야 한다.


### 2. 자동 완성 기능
- [ ] 자동 완성 기능은 **상품명으로만** 동작해야 한다.
- [ ] 자동 완성 결과가 **5개만 조회되도록 설정**해야 한다.

<br/>

## ✅ 시스템 아키텍처
<img width="794" height="515" alt="image" src="https://github.com/user-attachments/assets/47e465c6-d11b-4ce9-aa46-bf862278daa6" />

<br/>

## ✅ Dependency
- Spring Boot 3.4.5
- JDK 17
- Gradle
- Spring Data JPA
- MySQL
- ElasticSearch

<br/>

## ✅ ElasticSearch 인덱스 정의 및 검색 쿼리문
<b>1️⃣ [생성해야 할 인덱스 및 매핑]</b>
```
PUT /products
{
  "settings": {
    "analysis": {
      "filter": {
        "product_synonyms": {
          "type": "synonym",
          "synonyms": [
            "samsung, 삼성",
            "apple, 애플",
            "노트북, 랩탑, 컴퓨터, computer, laptop, notebook",
            "전화기, 휴대폰, 핸드폰, 스마트폰, 휴대전화, phone, smartphone, mobile phone, cell phone",
            "아이폰, iphone",
            "맥북, 맥, macbook, mac"
          ]
        }
      },
      "analyzer": {
        "products_name_analyzer": {
          "tokenizer": "nori_tokenizer",
          "filter": [
            "nori_part_of_speech",
            "nori_readingform",
            "lowercase",
            "product_synonyms"
          ]
        },
        "products_description_analyzer": {
          "char_filter": [
            "html_strip"
          ],
          "tokenizer": "nori_tokenizer",
          "filter": [
            "nori_part_of_speech",
            "nori_readingform",
            "lowercase"
          ]
        },
        "products_category_analyzer": {
          "tokenizer": "nori_tokenizer",
          "filter": [
            "nori_part_of_speech",
            "nori_readingform",
            "lowercase"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "id": {
        "type": "long"
      },
      "name": {
        "type": "text",
        "analyzer": "products_name_analyzer",
        "fields": {
          "auto_complete": {
            "type": "search_as_you_type",
            "analyzer": "products_name_analyzer"
          }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "products_description_analyzer"
      },
      "price": {
        "type": "integer"
      },
      "rating": {
        "type": "double"
      },
      "category": {
        "type": "text",
        "analyzer": "products_category_analyzer",
        "fields": {
          "raw": {
            "type": "keyword"
          }
        }
      }
    }
  }
}
```

<br/>

<b>2️⃣ [검색 기능]</b>
```
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "검색어",
            "fields": [
              "name^3",
              "description^1",
              "category^2"
            ],
            "fuzziness": "AUTO"
          }
        }
      ],
      "filter": [
        {
          "term": {
            "category.raw": "전자제품"
          }
        },
        {
          "range": {
            "price": {
              "gte": 500000,
              "lte": 2000000
            }
          }
        }
      ],
      "should": [
        {
          "range": {
            "rating": {
              "gt": 4.0
            }
          }
        }
      ]
    }
  },
  "highlight": {
    "pre_tags": ["<b>"],
    "post_tags": ["</b>"],
    "fields": {
      "name": {}
    }
  },
  "from": 0,
  "size": 5
}
```
<br/>

<b>3️⃣ [자동 완성 기능] </b>
```
POST /products/_search
{
  "query": {
    "multi_match": {
      "query": "________",
      "type": "bool_prefix",
      "fields": [
        "name.auto_complete",
        "name.auto_complete._2gram",
        "name.auto_complete._3gram"
      ]
    }
  },
  "size": 5
}
```
