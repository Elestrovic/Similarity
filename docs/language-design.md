# Similarity 言語仕様 — 階層番号方式

更新: 2026-12-11

状態: 再設計中。ここでの「確定」は言語設計上の合意を意味し、実装・安全性証明・性能測定の完了を意味しない。コード例は仕様検討用。旧構文・旧メモリ管理方式は [old/](old/) に保存し、現行仕様に自動的に引き継がない。

## 1. 設計原則

- 安全・高速・シンプルを同時に追求する低レイヤー言語。
- No GC / No Ownership: GCやRust方式の所有権規則を前提としない。安全性は別途検証する。
- No Compiler Guessing: 型推論を前提にせず宣言で型を指定する。確定済みの型や明示された制約を参照することとは区別する。
- 同じ機能は共通の語彙を利用し、既存機能の組合せで解決できる場合には新構文を増やさない。
- C/C++に言語・標準ライブラリを依存させないこと、ネイティブコード生成、セルフホスティング、長期互換性は研究目標。

## 2. 基本文法

### SYN-001 — 階層番号【基本仕様合意】

```similarity
0: func let main(attrib:private)
1: var let x(type:i32,value:10)
1: if(condit:true)
2: true
3: var let y(type:i32,value:20)
3: print(y)
1: print(x)
```

番号は行番号ではなく階層。インデントによらない。同階層の文は兄弟、より深い階層は直前の有効なブロック開始文に属する。階層が戻るとブロックが閉じる。閉じたブロックを番号だけで再開することはできない。括弧内の複数行には個別の階層番号を付けない。

### SYN-002 — 宣言と共通語彙【基本仕様合意】

基本形: `階層: 対象種別 操作 識別子(指定子:値,...)`。制御文・関数呼出し等は別の形を取る。

| 語彙 | 意味 |
| --- | --- |
| func / var / struct | 関数・変数・構造体 |
| let / change | 新規定義・既存の値の変更 |
| type / value | 型・値 |
| attrib / argument / returntype | 属性・引数・戻り値型 |
| condit | 条件 |
| if / true / false | 条件分岐と評価結果ごとの分岐 |
| and / or / not | 論理演算 |
| explore / return / print | 汎用探索（反復を包含）・復帰・出力 |
| target / range / algorithm | 探索対象・範囲・手順の指定 |
| until / start / end | 汎用範囲表現 |

語彙の意味は構文上の位置で区別する。属性値等を無条件にグローバル予約語にしない。正式な予約語一覧・字句規則・演算子・評価順序は未確定。演算式の前置記法（例: `+(x,1)`, `*(size(i32),10)`）は現行の検討記法。

### VAR-001 — 変数【基本仕様合意】

```similarity
1: var let x(type:i32,value:10)
1: var change x(value:20)
```

通常の変数宣言には型を明示する。changeは既存の値を変更し、型を変更しない。letは新しい定義を作る（シャドーイングも可能）。

### STRUCT-001 — 構造体【基本仕様合意】

```similarity
0: struct let Point(type:i32)
1: var let x(value:1)
1: var let y(value:2)
```

親のtypeは許容型の制約であり、自由に上書きできるデフォルトではない。単一型ならメンバー型を省略できる。複数型（例: `type:(i32,u64,bool)`）を指定した場合、各メンバーがどの型か明示する。親にtypeがなければメンバーごとに明示する。メンバー型は固定。構造体の配置・パディング・生成・メンバーアクセスの詳細は未確定。

## 3. 関数

| ID | 状態 | 仕様 |
| --- | --- | --- |
| FUNC-001 | 基本仕様合意 | func letで定義。argumentは名前付き型宣言の列。引数なしならargumentを省略。 |
| FUNC-002 | 合意 | returntypeで戻り値型を指定。戻り値なしなら省略。 |
| FUNC-003 | 基本仕様合意 | add(10,20) や example() のように直接呼ぶ。実引数の名前指定等は未確定。 |
| FUNC-004 | 方針合意 | 引数とローカル変数の名前衝突は禁止。ネスト時の厳密な範囲は要確認。 |
| FUNC-005 | 合意 | 引数は値渡し。argument changeで関数内の引数を変更できる。呼出し元のデータ変更には明示的なポインタを使う。 |
| FUNC-006 | 一部合意 | return(value) / return()。記述する場合は括弧必須。戻り値なしの末尾では省略可とした直近の方針。戻り値型の整合・全経路検査の詳細は要確定。 |
| FUNC-007 | 基本仕様合意 | attribは必須、既定値なし。privateは他関数から呼べない（自己再帰・エントリーポイントを除く）。packageは同一パッケージ、publicは外部からも可。ファイル内限定属性の名称file等は要最終確認。複数属性の構文は未確定。 |
| FUNC-008 | 基本仕様合意 | ブロックスコープ。内側から外側を参照・変更できる。内側の定義は外から見えない。同階層の再定義・内側の定義によるシャドーイングを許す。最も近い有効な定義、同スコープなら最新の定義を使う。 |
| FUNC-009 | 合意 | 再帰を許す。スタック上限・末尾再帰は未確定。 |
| FUNC-010 | 未決定 | 関数ポインタ。 |
| FUNC-011 | 未決定 | オーバーロード。 |
| FUNC-012 | 未決定 | ABI、呼出規約。 |

```similarity
0: func let add(attrib:public,argument:(x(type:i32),y(type:i32)),returntype:i32)
1: return(+(x,y))
0: func let main(attrib:private)
1: var let result(type:i32,value:add(10,20))
1: print(result)
```

同一スコープで再定義する場合、古い実体の寿命と既存ポインタの扱いは未確定。値の変更だけならchangeを使用する。

## 4. ポインタ

### PTR-001〜005 — 基本操作【合意】

```similarity
1: var let x(type:i32,value:10)
1: var let y(type:i32,value:30)
1: var let p(type:pointer(i32),value:address(x))
1: var let q(type:pointer(i32),value:p)
1: print(reference(p))
1: var change reference(p)(value:20)
1: var change p(value:address(y))
```

| ID | 操作 |
| --- | --- |
| PTR-001 | pointer(T) を変数の型として使用。ptrは採用しない。 |
| PTR-002 | address(x) はxのアドレスを取得。 |
| PTR-003 | reference(p) は参照先の値を取得。value:pはポインタ値のコピーであり、暗黙の参照外しはしない。 |
| PTR-004 | var change reference(p)(value:...) は参照先の値を変更。型・書込み可能性の検査が必要。 |
| PTR-005 | var change p(value:address(y)) はp自身のアドレス値を変更。参照先の値を変更しない。 |

### PTR-006 — 多重参照【構文案合意、意味の詳細は未確定】

```similarity
1: var let x(type:i32,value:10)
1: var let p(type:pointer(i32),value:address(x))
1: var let pp(type:pointer(i32),value:address(p))
1: print(reference(pp->p))
1: print(reference(pp->p->refers-to))
```

多重参照の入れ子を避け、矢印で参照経路を示す案。前者はpの保持するアドレス、後者は最終データを参照する意図。曖昧なreference(pp)はエラーとする方向。ポインタの段数・型表現、名前解決、再代入後の動的な経路、関数境界での扱いは未確定。この例を型安全な実装が完成したものとして扱わない。

### PTR-007 — アドレス計算【基本仕様合意】

```similarity
1: var change p(value:addr_calc(p,byte:4))
```

バイト数を明示してアドレスを計算する。正値は前方、負値は後方。addressと統合しない。計算自体はメモリアクセスではない。範囲・アラインメント・オーバーフロー等は検査仕様で定める。

### PTR-008 — NULL【基本方針合意】

通常のポインタはNULL禁止。互換性等の必要な箇所のみ明示的に許可する方針（例: pointer(i32,null:true) は仮構文）。NULLの参照外しは禁止。許可指定・表現・検査は未確定。

### PTR-009 — 型変換【基本方針合意】

```similarity
1: var let q(type:pointer(u8),value:convert(p,type:pointer(u8)))
```

ポインタ同士および整数との変換を安全性検査の下で認める方針。変換により元の領域・サイズ・権限が勝手に拡張されることはない。整数からの変換の来歴、許可条件等は未確定。

## 5. メモリ管理と安全性

MEM-001〜004およびPTR-010-01〜11は [memory-management.md](memory-management.md) を参照。全データ固有ID方式は廃止。Echoによる解放後アクセスの検査方式は研究中。

## 6. 制御フロー

[制御フロー仕様](control-flow.md)を参照。ifはtrue / falseを直下に配置し、片方だけでもよい。else ifはifのネストで表現し、elseはfalseで表現する。論理演算はand / or / notを採用する。反復は汎用探索構文exploreに包含する。target、range（until）、algorithm（標準ライブラリ）を分離する。探索中のデータ取得方法は未決定。

## 7. 未決定・次の検討

- CTRL-005-04（探索中のデータ取得）、後続の制御フロー仕様、評価順序・短絡評価。
- PTR-010-02（解放後アクセス）の具体的な静的／動的検査、続くメモリ安全性項目は制御フロー設計後に再開。
- 演算子、数値・文字列・配列、列挙・タグ付きユニオン、構造体操作、I/O。
- 正式な文法（EBNF等）、型規則、エラー診断、ABI、MIRとコンパイラ内部構成。
- GitHubの現行実装状況とCodeberg側の実験は区別する。設計合意を実装済みとみなさない。

旧untilは汎用範囲表現として再利用する方針（詳細は制御フロー仕様）。旧here / asfor、番号付き引数、Func等は旧資料に保存し、今回の採用事項とは区別する。
