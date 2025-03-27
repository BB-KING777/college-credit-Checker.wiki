# 立命館大学単位チェッカーの学部対応JSON編集ガイド

## 概要

このドキュメントでは、立命館大学のカリキュラムデータベースを構成するJSONファイルの構造と、新しい学部・学科・コースを追加する方法について説明します。

## ファイル構成

システムは以下の3種類のJSONファイルで構成されています：

1. **メインデータベースファイル** (`RitsumeiAll.json`): 大学全体の学部・学科構造を定義
2. **卒業要件ファイル**: 各学部・学科の卒業要件を定義（ファイル名は任意、例: `Jorisotsu.json`）
3. **授業カテゴリファイル**: 各学部・学科の科目カテゴリとコース別の科目を定義（ファイル名は任意、例: `Jorijugyo.json`）

## 各ファイルの構造と編集方法

### 1. メインデータベースファイル (RitsumeiAll.json)

このファイルは大学全体の学部・学科・コース構造を定義します。

#### 基本構造
```json
{
  "faculties": [
    {
      "id": "学部ID",
      "name": "学部名",
      "departments": [
        {
          "id": "学科ID",
          "name": "学科名",
          "hasCourses": true/false,
          "requirementsFile": "卒業要件ファイル名.json",
          "courseCategoriesFile": "授業カテゴリファイル名.json",
          "courses": [
            { "id": "コースID", "name": "コース名" },
            ...
          ]
        },
        ...
      ]
    },
    ...
  ]
}
```

#### 新しい学部を追加する場合
`faculties` 配列に新しい要素を追加します：

```json
{
  "id": "新学部のID（短い英字コード）",
  "name": "新学部の正式名称",
  "departments": [
    // 学科情報（下記参照）
  ]
}
```

#### 新しい学科を追加する場合
該当学部の `departments` 配列に新しい要素を追加します：

```json
{
  "id": "新学科のID（短い英字コード）",
  "name": "新学科の正式名称",
  "hasCourses": true,  // コース制がある場合はtrue、ない場合はfalse
  "requirementsFile": "新学科の卒業要件ファイル名.json",
  "courseCategoriesFile": "新学科の授業カテゴリファイル名.json",
  "courses": [
    // コース制がある場合のみ必要
    { "id": "コースID", "name": "コース名" },
    ...
  ]
}
```

#### 新しいコースを追加する場合
該当学科の `courses` 配列に新しい要素を追加します：

```json
{ "id": "新コースのID（短い英字コード）", "name": "新コースの正式名称" }
```

### 2. 卒業要件ファイル (〇〇sotsu.json)

このファイルは各学部・学科の卒業に必要な単位数や必修科目を定義します。

#### 基本構造
```json
{
  "requirements": {
    "学部ID_学科ID": {
      "common": {
        "total": 卒業に必要な総単位数,
        "foreignLanguage": 外国語科目の必要単位数,
        "generalEducation": 一般教養科目の必要単位数,
        "specializedBasic": 専門基礎科目の必要単位数,
        "specializedCommon": 専門共通科目の必要単位数,
        "specializedCore": 専門コア科目の必要単位数,
        "totalSpecialized": 専門科目合計の必要単位数
      },
      "hasCourses": true/false,
      "courses": {
        "コースID": {
          "requiredCourses": ["必修科目名1", "必修科目名2", ...]
        },
        ...
      }
    }
  }
}
```

#### 新しい学部・学科の卒業要件を追加する場合
1. 新しいファイルを作成するか、既存のファイルに新しいエントリを追加します
2. ファイル名は任意ですが、わかりやすい命名規則を使用することをお勧めします（例：`Jorisotsu.json` は情報理工学部の卒業要件）
3. `requirements` オブジェクトに `"学部ID_学科ID"` という形式のキーで新しいエントリを追加します

例：
```json
"新学部ID_新学科ID": {
  "common": {
    "total": 124,
    "foreignLanguage": 10,
    ...
  },
  "hasCourses": true,
  "courses": {
    "コースID": {
      "requiredCourses": ["必修科目1", "必修科目2", ...]
    },
    ...
  }
}
```

### 3. 授業カテゴリファイル (〇〇jugyo.json)

このファイルは各カテゴリに属する科目リストと、コース別の専門科目を定義します。

#### 基本構造
```json
{
  "courseCategories": {
    "学部ID_学科ID": {
      "hasCourses": true/false,
      "foreignLanguage": [
        "外国語科目1", "外国語科目2", ...
      ],
      "generalEducation": [
        "一般教養科目1", "一般教養科目2", ...
      ],
      "specializedBasic": [
        "専門基礎科目1", "専門基礎科目2", ...
      ],
      "specializedCommon": [
        "専門共通科目1", "専門共通科目2", ...
      ],
      "careerGlobal": [
        "キャリア・グローバル科目1", "キャリア・グローバル科目2", ...
      ],
      "specializedCore": {
        "common": [
          "共通専門コア科目1", "共通専門コア科目2", ...
        ],
        "コースID": [
          "コース専門科目1", "コース専門科目2", ...
        ],
        ...
      }
    }
  }
}
```

#### 新しい学部・学科の授業カテゴリを追加する場合
1. 新しいファイルを作成するか、既存のファイルに新しいエントリを追加します
2. ファイル名は任意ですが、わかりやすい命名規則を使用することをお勧めします（例：`Jorijugyo.json` は情報理工学部の授業カテゴリ）
3. `courseCategories` オブジェクトに `"学部ID_学科ID"` という形式のキーで新しいエントリを追加します

例：
```json
"新学部ID_新学科ID": {
  "hasCourses": true,
  "foreignLanguage": [
    "英語科目A", "英語科目B", ...
  ],
  ...
  "specializedCore": {
    "common": [
      "共通必修科目X", "共通必修科目Y", ...
    ],
    "コースID1": [
      "コース専門科目A", "コース専門科目B", ...
    ],
    "コースID2": [
      "コース専門科目C", "コース専門科目D", ...
    ],
    ...
  }
}
```

## 新しい学部・学科の追加例

### 例：経済学部・経済学科を追加する場合

#### 1. RitsumeiAll.json への追加
```json
{
  "faculties": [
    // 既存の学部情報...
    {
      "id": "eco",
      "name": "経済学部",
      "departments": [
        {
          "id": "ec",
          "name": "経済学科",
          "hasCourses": true,
          "requirementsFile": "EcoRequirement.json",
          "courseCategoriesFile": "EcoCategory.json",
          "courses": [
            { "id": "ge", "name": "グローバル経済コース" },
            { "id": "de", "name": "データ経済コース" }
          ]
        }
      ]
    }
  ]
}
```

#### 2. 卒業要件ファイル (例: EcoRequirement.json) の作成
```json
{
  "requirements": {
    "eco_ec": {
      "common": {
        "total": 124,
        "foreignLanguage": 12,
        "generalEducation": 16,
        "specializedBasic": 24,
        "specializedCommon": 20,
        "specializedCore": 42,
        "totalSpecialized": 96
      },
      "hasCourses": true,
      "courses": {
        "ge": {
          "requiredCourses": ["国際経済学", "開発経済学", "卒業研究1", "卒業研究2"]
        },
        "de": {
          "requiredCourses": ["計量経済学", "経済データ分析", "卒業研究1", "卒業研究2"]
        }
      }
    }
  }
}
```

#### 3. 授業カテゴリファイル (例: EcoCategory.json) の作成
```json
{
  "courseCategories": {
    "eco_ec": {
      "hasCourses": true,
      "foreignLanguage": [
        "英語入門 091", "英語初級 101", "英語中級 105", ...
      ],
      "generalEducation": [
        "現代社会と法", "科学と技術の歴史", ...
      ],
      "specializedBasic": [
        "経済学入門", "ミクロ経済学", "マクロ経済学", ...
      ],
      "specializedCommon": [
        "統計学", "財政学", "金融論", ...
      ],
      "careerGlobal": [
        "ビジネス英語", "キャリア形成論", ...
      ],
      "specializedCore": {
        "common": [
          "経済原論", "経済思想史", "経済史", "卒業研究1", "卒業研究2"
        ],
        "ge": [
          "国際経済学", "開発経済学", "国際金融論", ...
        ],
        "de": [
          "計量経済学", "経済データ分析", "ビッグデータ経済学", ...
        ]
      }
    }
  }
}
```

## 注意事項

1. **ID命名規則**: 学部・学科・コースのIDは、短い英字コードを推奨します（例：情報理工学部=ise）
2. **ファイル名**: ファイル名は任意ですが、内容がわかるような命名を心がけてください（例：学部名や「requirement」「category」などの単語を含める）
3. **参照整合性**: 
   - メインファイルで参照するファイル名が正確であることを確認（requirementsFile, courseCategoriesFile）
   - 同一学部・学科のIDが全ファイルで一致していることを確認
4. **必須フィールド**: 各ファイルの基本構造に示されているすべてのフィールドは必須です
5. **コース制**: コース制がない学科の場合は `hasCourses` を `false` に設定し、`courses` 配列を省略

## バックアップの推奨

編集前に既存のJSONファイルのバックアップを取ることを強く推奨します。

## 付録：フィールド・キー一覧と意味

### メインデータベースファイル (RitsumeiAll.json)

| フィールド | 階層 | 型 | 説明 |
|------------|------|-----|------|
| `faculties` | トップレベル | 配列 | 学部一覧を格納する配列 |
| `id` | faculties要素 | 文字列 | 学部を識別するための短い英字コード（例：`ise`） |
| `name` | faculties要素 | 文字列 | 学部の正式名称（例：`情報理工学部`） |
| `departments` | faculties要素 | 配列 | 学部に属する学科一覧を格納する配列 |
| `id` | departments要素 | 文字列 | 学科を識別するための短い英字コード（例：`is`） |
| `name` | departments要素 | 文字列 | 学科の正式名称（例：`情報理工学科`） |
| `hasCourses` | departments要素 | 真偽値 | コース制があるかどうか（`true`/`false`） |
| `requirementsFile` | departments要素 | 文字列 | 卒業要件ファイルのファイル名 |
| `courseCategoriesFile` | departments要素 | 文字列 | 授業カテゴリファイルのファイル名 |
| `courses` | departments要素 | 配列 | 学科に属するコース一覧を格納する配列 |
| `id` | courses要素 | 文字列 | コースを識別するための短い英字コード（例：`sa`） |
| `name` | courses要素 | 文字列 | コースの正式名称（例：`システムアーキテクトコース`） |

### 卒業要件ファイル

| フィールド | 階層 | 型 | 説明 |
|------------|------|-----|------|
| `requirements` | トップレベル | オブジェクト | 学部・学科ごとの卒業要件を格納 |
| `{学部ID}_{学科ID}` | requirements内 | オブジェクト | 特定の学部・学科の卒業要件（例：`ise_is`） |
| `common` | 学部・学科レベル | オブジェクト | 全コース共通の卒業要件 |
| `total` | common内 | 数値 | 卒業に必要な総単位数 |
| `foreignLanguage` | common内 | 数値 | 外国語科目で必要な単位数 |
| `generalEducation` | common内 | 数値 | 一般教養科目で必要な単位数 |
| `specializedBasic` | common内 | 数値 | 専門基礎科目で必要な単位数 |
| `specializedCommon` | common内 | 数値 | 専門共通科目で必要な単位数 |
| `specializedCore` | common内 | 数値 | 専門コア科目で必要な単位数 |
| `totalSpecialized` | common内 | 数値 | 専門科目全体で必要な単位数 |
| `hasCourses` | 学部・学科レベル | 真偽値 | コース制があるかどうか（`true`/`false`） |
| `courses` | 学部・学科レベル | オブジェクト | コースごとの要件 |
| `{コースID}` | courses内 | オブジェクト | 特定のコースの要件（例：`sa`） |
| `requiredCourses` | コースレベル | 配列 | そのコースで必修となる科目名の配列 |

### 授業カテゴリファイル

| フィールド | 階層 | 型 | 説明 |
|------------|------|-----|------|
| `courseCategories` | トップレベル | オブジェクト | 学部・学科ごとの科目カテゴリを格納 |
| `{学部ID}_{学科ID}` | courseCategories内 | オブジェクト | 特定の学部・学科の科目カテゴリ（例：`ise_is`） |
| `hasCourses` | 学部・学科レベル | 真偽値 | コース制があるかどうか（`true`/`false`） |
| `foreignLanguage` | 学部・学科レベル | 配列 | 外国語科目のリスト |
| `generalEducation` | 学部・学科レベル | 配列 | 一般教養科目のリスト |
| `specializedBasic` | 学部・学科レベル | 配列 | 専門基礎科目のリスト |
| `specializedCommon` | 学部・学科レベル | 配列 | 専門共通科目のリスト |
| `careerGlobal` | 学部・学科レベル | 配列 | キャリア・グローバル科目のリスト |
| `specializedCore` | 学部・学科レベル | オブジェクト | 専門コア科目のカテゴリ |
| `common` | specializedCore内 | 配列 | 全コース共通の専門コア科目リスト |
| `{コースID}` | specializedCore内 | 配列 | 特定のコースの専門コア科目リスト（例：`sa`） |