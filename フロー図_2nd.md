# バッチ処理

```mermaid

flowchart TD
    A([handle 開始]) --> B[ログ出力: バージョン情報]
    B --> C[setupInitialData 呼び出し]
    C --> D[getReservationData 実行]
    D --> E[getReservationFormData 実行]
    E --> F[フォームデータを元に<br>予約ID → 人数マップ生成<br>calculatedReservations]
    F --> G[availableSlot をループ]

    G --> H[各 availableSlot 内の<br>bookings をループ]
    H --> I{{予約が有効か？<br>ステータス / 削除 / フォームあり}}
    I -->|No| Z1([スキップ: 処理対象外])
    I -->|Yes| J[予約タイプ判定<br>normal/membership]
    J --> K[ファイル名決定]

    K --> L{{ファイル存在するか？}}
    L -->|Yes| M[ファイル読み取り → processed 確認]
    M --> N{{processed = true？}}
    N -->|Yes| Z2([スキップ: 送信済])
    N -->|No| O[人数分ループ: QRコード存在チェック]

    O --> P["ループ i = 1 〜 人数"]
    P --> Q{{QRコード存在するか？}}
    Q -->|Yes| R{{i < count ?}}
    Q -->|No| S[QRコード再生成]
    S --> T{{再生成成功？}}
    T -->|No| U([ログ出力 → continue 2])
    T -->|Yes| R
    R -->|Yes| V[次のiへ]
    V --> P
    R -->|No| W[メール送信]

    W --> X{{送信成功？}}
    X -->|Yes| Y[processed=trueに更新]
    X -->|No| Z([ログ出力 → 次の予約へ])
    Y --> AA([次の予約へ])
    
    L -->|No| AB[ログ出力: 新規予約として処理]
    AB --> AC[ファイル保存]
    AC --> AD{{保存成功？}}
    AD -->|No| AE([ログ出力 → continue])
    AD -->|Yes| AF["ループ i = 1 〜 人数"]
    AF --> AG[QRコード生成]
    AG --> AH{{成功？}}
    AH -->|No| AI([ログ出力 → continue 2])
    AH -->|Yes| AJ{{i < count ?}}
    AJ -->|Yes| AK[次のiへ]
    AK --> AF
    AJ -->|No| AL[メール送信]
    AL --> AM{{送信成功？}}
    AM -->|Yes| AN[processed=trueに更新]
    AM -->|No| AO([ログ出力 → continue])
    AN --> AP([次の予約へ])
```