# toposoid-deduction-unit-table-vector-match-web
This is a WEB API that works as a microservice within the toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice makes inferences by matching table-data to a knowledge database.

[![Test And Build](https://github.com/toposoid/toposoid-deduction-unit-table-vector-match-web/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-deduction-unit-table-vector-match-web/actions/workflows/action-main.yml)

## Requirements
* Docker version 29.4.x, or late
* docker-compose version 5.1.x

## Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: at least 40G of HDD(Total required Docker Image size)
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.


## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.
## Usage
- Execute the following on the Docker host.
```bash
# Please refer to the following for information on registering data to try deduction.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-table-vector-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-table-vector-match-web && ./get_test_token.sh") && TABLE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=2"   -F "url=https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040292480&fileKind=1") && URL=$(echo "$TABLE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
  "premiseList": [],
  "premiseLogicRelation": [],
  "claimList": [
    {
      "sentence": "証拠データあります。",
      "lang": "ja_JP",
      "extentInfoJson": "{}",
      "isNegativeSentence": false,
      "knowledgeForImages": [],
      "knowledgeForTables": [
        {
          "id": "",
          "tableReference": {
            "reference": {
              "url": "'$URL'",
              "surface": "データが",
              "surfaceIndex": "0",
              "isWholeSentence": false,
              "originalUrlOrReference": "https://www.e-stat.go.jp/stat-search/file-download?statInfId=000001086170&fileKind=0",
              "metaInformations": []
            },
            "skipHeaderRows": 5,
            "skipRowList": [],
            "multiHeaderRows": 4,
            "sheetNameForExcel": "se0101"
          }
        }
      ],
      "knowledgeForDocument": {
        "id": "",
        "filename": "",
        "url": "",
        "titleOfTopPage": ""
      },
      "documentPageReference": {
        "pageNo": -1,
        "references": [],
        "tableOfContents": [],
        "headlines": []
      }
    }
  ],
  "claimLogicRelation": []
}' http://localhost:9002/registerForManual
```
```bash
# Deduction
cat <<'EOT' > template.sh
TARGET_JSON=$(cat <<EOF
{
  "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "54adb88f-1eb6-4124-98ea-250d1fdf86ea-2": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "あります。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "あります。",
            "normalizedNameYomi": "ある",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "有る",
            "currentId": 2,
            "morphemes": [
              "動詞,*,子音動詞ラ行,基本連用形",
              "接尾辞,動詞性接尾辞,動詞性接尾辞ます型,基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "b2e53cc0-5d48-4721-aece-66a608e0a5bf",
          "nodeId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-2",
          "sentenceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea"
        },
        "54adb88f-1eb6-4124-98ea-250d1fdf86ea-1": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "一": "数量"
            },
            "rangeExpressions": {
              "一": {
                "prefix": "",
                "quantity": "1",
                "unit": "つ",
                "range": "1"
              }
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "一つ",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "いちつ",
            "normalizedNameYomi": "いちつ",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "一",
            "currentId": 1,
            "morphemes": [
              "名詞,数詞,*,*",
              "接尾辞,名詞性名詞助数辞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "無格"
          },
          "propositionId": "b2e53cc0-5d48-4721-aece-66a608e0a5bf",
          "nodeId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-1",
          "sentenceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea"
        },
        "54adb88f-1eb6-4124-98ea-250d1fdf86ea-0": {
          "localContext": {
            "domains": {
              "証拠": "政治",
              "サンプル": "ビジネス"
            },
            "categories": {
              "証拠": "抽象物",
              "サンプル": "人工物-その他"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": [
              {
                "source": "https://www.e-stat.go.jp/stat-search/file-download?statInfId=000001086170&fileKind=0",
                "url": "$URL",
                "featureInputType": 0,
                "propositionId": "b2e53cc0-5d48-4721-aece-66a608e0a5bf",
                "featureExtendedFields": {},
                "sentenceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea",
                "featureId": "$FEATURE_ID",
                "featureType": 2
              }
            ]
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "証拠サンプルが",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "しょうこさんぷるが",
            "normalizedNameYomi": "しょうこさんぷる",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "証拠",
            "currentId": 0,
            "morphemes": [
              "名詞,普通名詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ガ格"
          },
          "propositionId": "b2e53cc0-5d48-4721-aece-66a608e0a5bf",
          "nodeId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-0",
          "sentenceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-2",
          "sourceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-1",
          "logicType": "-",
          "caseStr": "無格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-2",
          "sourceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea-0",
          "logicType": "-",
          "caseStr": "ガ格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "b2e53cc0-5d48-4721-aece-66a608e0a5bf",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea",
        "sentenceId": "54adb88f-1eb6-4124-98ea-250d1fdf86ea",
        "sentence": "証拠サンプルが一つあります。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": $COVERED_EDGES,
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}
EOF
)
EOT

TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-table-vector-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-table-vector-match-web && ./get_test_token.sh") && TABLE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=https://www.e-stat.go.jp/stat-search/file-download?statInfId=000001086170&fileKind=0") && URL=$(echo "$TABLE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && FEATURE_ID=$(basename "$URL" .jpg) && DEDUCTION_OUTPUT=$(COVERED_EDGES="[]" && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d "$TARGET_JSON" http://localhost:9101/execute) &&  COVERED_EDGES=$(echo $DEDUCTION_OUTPUT | jq '.. | .coveredPropositionEdges? // empty') && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' --data-binary @- <<< "$TARGET_JSON" http://localhost:9107/execute
```

## Output
```json
[
  {
    "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
    "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
    "coveredPropositionEdges": [
      {
        "sourceNode": {
          "terminalSurface": "ペットが",
          "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2a813-d205-702d-a1bc-7e5129789c74",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2a813-d208-700c-a03e-4a0a5faf4ece",
                "featureType": 1,
                "similarity": 0.9506547
              },
              "nodeType": 1,
              "deductionUnit": "ClauseImageMatch",
              "nodeId": "01a2a813-d208-700c-a03e-4a0a5faf4ece",
              "sentenceId": "01a2a813-d206-7186-ab3e-4a5f94448021",
              "isDenialWord": false,
              "caseNameOnEdge": "ガ格"
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "います。",
          "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2a813-d205-702d-a1bc-7e5129789c74",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "",
                "featureType": -1,
                "similarity": -1
              },
              "nodeType": 1,
              "deductionUnit": "ClauseImageMatch",
              "nodeId": "01a2a813-d206-7186-ab3e-4a5f94448021-2",
              "sentenceId": "01a2a813-d206-7186-ab3e-4a5f94448021",
              "isDenialWord": false,
              "caseNameOnEdge": "ガ格"
            }
          ]
        }
      }
    ]
  }
]
```

## For details on Input Json
see below.
* ref. https://github.com/toposoid/toposoid-deduction-admin-web?tab=readme-ov-file#json-details

# Note
* This microservice uses 9104 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.


## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
