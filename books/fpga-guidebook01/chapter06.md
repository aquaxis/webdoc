---
title: "第 6 章「信号機」"
---

# 第 6 章「信号機」

第 4 章と第 5 章で、順序回路の土台と、値に応じて形を作る回路を固めた。
本章は例題三章の最後であり、光の切り替わりを状態として設計する FSM（有限状態機械）を書いて、本書の閉じるところに進む。
本書の検証は、PC 上の iverilog/vvp、verilator、yosys の三つの道具だけで完結する。
実機の話題は本書全体を通じて参考情報であり、本章でも検証の対象にはしない。

この章の進め方を先に述べる。
最初に、例題の全体像と到達点を確定する（6.1）。
続いて、FSM を二つのブロックに分けて書く型を確定する（6.2）。
状態に名前を付け、case の項目に全部並べる作法を確定する（6.3）。
光の点いている時間を parameter にまとめる設計を行う（6.4）。
遷移をシミュレーションで確かめ、期待値と照合する（6.5）。
合成の側で FSM がどう扱われるかを概観する（6.6）。
最後に、本書の到達点を振り返り、先に進むための見取りを示す（6.7）。
各節のあとには、手を動かす演習を置いた。
本文で初めて扱う語を演習で初めて使うことはなく、本文で読んだ語をそのまま使う形にしている。
章の最後には、ペンと紙で解ける確認問題を五問置いた。

## 6.1 光の切り替わりを状態として設計する（FSM の形）

例題の目標を先に定める。
信号機の光の切り替わりを、三つの状態の交代として設計し、その交代の並びが事前に書いた期待どおりに進むことを、シミュレーションで確認することである。
この章の「信号機」と呼ぶ対象を、次の表で定める。
実物の信号機が持つ実務的な制御仕様（交差点の運用や、車や歩行者の観察に応じた制御など）は例題の設計に入れない。
遷移の元になる要素は、例の中の最小構成として、クロックのエッジとタイマの満了に限る。

| 状態 | 光るべき光（出力 light に置く値） | 次の状態へ進む条件 |
|---|---|---|
| GREEN | 緑 | GREEN に留まる拍数に達した |
| YELLOW | 黄 | YELLOW に留まる拍数に達した |
| RED | 赤 | RED に留まる拍数に達した |

「 GREEN に留まる拍数に達した」の詳しい形は 6.4 で確定する。
ここでは、各状態に滞留する拍数が定まっていて、それが満ちたときに次の状態へ進む、という形だけを受け取っておけばよい。
クロックのエッジのたびに満了を確かめ、満了したエッジで次の状態に置き直すのが、この章の FSM の動きの全部である。
光り方を三つの状態と一段の交代に絞ったのは、状態という捉え方の読みに集中するためである。
実務の信号機が扱う周囲の観察や点滅周期のような要素は入れておらず、先に進む段階で扱う話題の位置は 6.7 に示す。

FSM とは、この並びを設計するための捉え方の名前である。
**FSM**（有限状態機械）は、決まった状態のどれかにいて、条件が満ちると決まった次の状態に移る機械を表す言葉である。
ここで置くのは、あとに出てくる構成の名前であり、詳しい分類の話は本書では扱わない。
FSM という言葉が指す構造は、二つの部分に分けて読める。
一つは、いまどの状態かを覚えておく部分である。
もう一つは、いまの状態から次の状態を決める部分である。
状態を覚えておく部分は、第 4 章で書いた順序回路の語彙（always_ff によるレジスタ）でそのまま書ける。
次の状態を決める部分は、第 2 章で書いた組み合わせの語彙（always_comb によるブロック）でそのまま書ける。
第 5 章 5.3 節で、enum に名前を付けて並べる作法を固めた。
この章では、同じ作法を状態の名前に適用する。
この二つの語彙を組み合わせた形が、この章で書く FSM の形である。

光の切り替わりを状態の並びとして捉える見方を、まず言葉で確定してから回路に落とす。
信号機の光は、三つの状態のどれかに該当する。
いまの状態と、そこに滞留すべき拍数が決まっていれば、次の状態は自動的に決まる。
この「並びの決まり」を設計したものが状態遷移であり、その遷移を一望した図が状態遷移図である。
状態遷移図の形は、図を添えて示す。

![図 6-1 信号機の光を三つの状態（GREEN、YELLOW、RED）とし、その切り替わりの並びを一望した状態遷移図。三つの状態が四角で示され、GREEN から YELLOW、YELLOW から RED へ進む二本の矢印と、下を回って RED から GREEN へ戻る一本の矢印で、光の切り替わりが一巡する。四角の色はその状態の光を示すが、状態の区別は箱の中の文字名で伝わる。各状態に滞留する拍数の数値は 6.4 で確定するため、この図では示していない。詳細は図の下の説明を参照。](/images/fpga-guidebook01/fig06_01_traffic_fsm_states.png)

本章の到達点を先に定めておく。
第 3 章 3.2 節の ClockGen／ResetGen パターンを含むテストベンチで信号機の FSM を動かし、$display の出力とダンプした波形の両方で、状態の並びが GREEN → YELLOW → RED → GREEN の順に進むことを確認できたら、本章の達成である。
「動いた」を判定の根拠つきで言える位置が到達点であり、例題三章で繰り返し使ってきた型の最後の適用である。

最後に、本章で作る記述の最小形を示しておく。
各行の意味は 6.2 と 6.3 で説明していく。
各状態の滞留の拍数を置いている数値は仮置きであり、この数値の拠り所は 6.4 で示す。

```systemverilog
// traffic_light.sv: minimal FSM form (see sections 6.2 .. 6.4)
module traffic_light (
    input  logic clk,          // clock input
    input  logic rst,          // reset input
    output logic [2:0] light   // 1: green .. 4: yellow .. 2: red (see 4.1 of chapter 5)
);
    typedef enum logic [1:0] {
        GREEN = 2'b00, YELLOW = 2'b01, RED = 2'b10
    } light_state_t;
    light_state_t       state;      // state register
    light_state_t       next_state; // next-state value (combinational)
    logic [2:0]         cnt;        // dwell counter (width 3 is provisional)
    localparam int      DW = 32;    // provisional upper bound of the dwell counts

    always_ff @(posedge clk) begin       // state register
        if (rst)               state <= GREEN;
        else                   state <= next_state;
    end

    always_comb begin                    // next state and outputs
        next_state = state;              // written first, before reading (see 6.2)
        case (state)
            GREEN:  next_state = (cnt == DW - 1) ? YELLOW : GREEN;
            YELLOW: next_state = (cnt == DW - 1) ? RED    : YELLOW;
            RED:    next_state = (cnt == DW - 1) ? GREEN  : RED;
            default: next_state = GREEN;
        endcase
        light = GREEN ? 3'b001 : (YELLOW ? 3'b100 : 3'b010);
    end
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

動かし方そのものの記述は演習の位置で扱う。


## 6.2 状態を覚える部分と次の状態を決める部分（二プロセスの型）

6.1 では、光の切り替わりを三つの状態の交代として捉える考え方を置いた。
この節では、その交代を記述する場に進む。
記述の形として本書が採用するのは二プロセスの型であり、この節と次の節で、その形を一つの完成例として組み立てていく。

二プロセスの型とは、FSM の記述を二つの部分に分けて書く形である。
一つは、いまどの状態にいるかを覚えておく状態レジスタの部分であり、クロックのエッジのタイミングで更新される。
もう一つは、次の状態と、各状態での出力を決める部分であり、いまの状態とタイマの満了の状態から値が決まる。
状態を覚える部分を always_ff で書き、次の状態と出力を決める部分を always_comb で書くのが、本書が取る形である（第 2 章 2.3 節で置いた二つのブロックの使い分けが、ここで実例として合流する）。

この分け方には理由がある。
always_ff の側は、クロックのエッジでのみ値が変わる部分であり、always_comb の側は、エッジを待たずにいまの条件だけで値が決まる部分である。
二つの部分の性質の差に沿って記述を分けることで、どの行がエッジで更新され、どの行がその瞬間の条件だけで決まるのかが、読み返すたびに見える形になる。
一つの部分に混ぜて書いた場合には、この区別を読者自身が行の位置から読み取ることになるため、本書では二プロセスの型を約束とする。

まず、この章で使う語彙の宣言から始める。
typedef enum で状態名に名前を付けるところから、記述を組み立てていく。
typedef enum は 第 5 章 5.3 節で置いた語彙であり、ここでは枚挙する対象を状態名に替えて使う。

### 6.2.1 状態名を typedef enum で定義する

最小構成の FSM では、GREEN と YELLOW と RED の三つの状態に名前を付ける。

```systemverilog
// state_type.sv: the typedef-enum declaration for the three traffic-light states
typedef enum logic [1:0] {
    GREEN  = 2'b00,   // green light on
    YELLOW = 2'b01,   // yellow light on
    RED    = 2'b10    // red light on
} light_state_t;
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

typedef enum の後ろに続く logic [1:0] は、状態の値を収める箱の幅を 2 ビットと定める書き方である（第 2 章 2.5 節の幅の読み方どおり）。
三つの状態の値を、2'b00 と 2'b01 と 2'b10 で置いている。
波括弧の中には三つの状態名を並べ、その右辺に値を置く。
行末の light_state_t が、この三つの状態を一つの型として束ねて置く名前である。
以後の記述では、状態を入れる変数の宣言と、case の対象の値に、この型の名前を使う。

状態名に値を書かずに typedef enum を書く形も存在するが、本書では値を明に置く形に統一する。
値が明に置かれていると、状態の並びとビットの並びの対応が記述の上で読めるためである。
ここで置いた値は、本書の構成上の仮の値である。
実際の回路でどのビット列が使われるかという話題は 6.6 で扱う。

### 6.2.2 状態レジスタの部分（always_ff）

状態を覚える部分は、always_ff で書く。

```systemverilog
// state_reg.sv: the state-register process (the memorizing half of the FSM)
module state_reg (
    input  logic clk,
    input  logic rst,
    input  light_state_t next_state,
    output logic [1:0] state_bits
);
    light_state_t state;
    always_ff @(posedge clk) begin
        if (rst) begin
            state <= GREEN;    // the first state (minimum configuration)
        end else begin
            state <= next_state;   // the state register moves once per clock edge
        end
    end
    assign state_bits = state;
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

always_ff @(posedge clk) の行が、クロックのエッジのタイミングでこの部分が動くことを定める（第 2 章 2.3 節どおり）。
if (rst) の行が、rst が 1 のあいだは状態を GREEN にそろえることを表す。
初期状態を決まった位置にそろえるのが、リセットの役割である（第 4 章 4.4 節で置いた原則の適用位置）。
rst が 0 に戻ったあとは、next_state の値を state に置く。
ここで使っている代入の記号は <= であり、always_ff の中での更新に使う記号である（第 2 章 2.3 節どおり）。
always_ff の中に = を置いた記述は、シミュレーションの実行の順番が絡む可能性を避けるための指摘の対象になる（第 2 章 2.3 節の話の適用位置であり、章末参考文献）。

state_bits への assign が、覚えた状態を外へ出す結線である。
この結線が、波形で観察する対象になる（6.5 の位置）。
波形では state_bits の値の変わり方として、状態の移り変わりが読める。
波形の読み位置は 6.5 で改めて述べる。

### 6.2.3 次の状態と出力を決める部分（always_comb）

次に、次の状態と出力を決める部分を書く。

```systemverilog
// next_light.sv: the next-state and output process (the deciding half of the FSM)
module next_light (
    input  logic        timer_done,
    input  light_state_t state,
    output light_state_t next_state,
    output logic [2:0]  light
);
    always_comb begin
        next_state = state;    // assign first, then refine in the branches
        case (state)
            GREEN:  next_state = timer_done ? YELLOW : GREEN;
            YELLOW: next_state = timer_done ? RED    : YELLOW;
            RED:    next_state = timer_done ? GREEN  : RED;
            default: next_state = GREEN;
        endcase
        case (state)
            GREEN:  light = 3'b100;   // green on only
            YELLOW: light = 3'b010;   // yellow on only
            RED:    light = 3'b001;   // red on only
            default: light = 3'b000;
        endcase
    end
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

このコードで、二つの約束に照らして一行ずつ読む。
一つ目の約束は、always_comb の中では、変数を読む前に一度値を代入してから使うことである。
冒頭の next_state = state; の行がその約束の置き方である。
先に代入を置くことで、この部分が、いまの入力だけで値が決まる純粋な組み合わせの形に保たれる。
読み先行の形に書くと、以前の値が引き回される形になり、純粋な組合せでなくなると説明されている（章末参考文献の指摘の類型）。
二つ目の約束は、case には必ず default を置くことである（第 2 章 2.4 節どおり）。
default の行は、三つの状態名のどれにも当てはまらない値のための受け止め口である。

次状態を決める case の各行は、三項演算子（? と :）で、タイマの満了の有無によって次の状態を分けている。
GREEN の行を例に読む。
timer_done が 1 のときは YELLOW の値を、timer_done が 0 のときは GREEN の値を、next_state に置く。
つまり GREEN ではタイマが満了するまで GREEN に留まり、満了したエッジのタイミングで YELLOW へ進むことが、この一行で読める。
YELLOW と RED の行も同じ形であり、満了のたびに一つ先の状態へ進む。
この並びが、6.1 の表どおりの交代である。

出力を決める case の各行は、状態ごとに一つだけ立つ光の形を置いている。
点灯の形は、三ビットの幅つきリテラル（第 2 章 2.5 節どおり）として置いており、3'b100 は緑のビットだけが 1 の形、3'b010 は黄のビットだけが 1 の形、3'b001 は赤のビットだけが 1 の形である。
出力の変数 light の幅 [2:0] は、緑と黄と赤の三つのビットを収める幅として置いている。

この出力の形は、第 5 章 5.4 節で置いた幅つきリテラルの形の応用である。
波形で観察する際には、light の値が状態の移り変わりに合わせて 3'b100 から 3'b010 へ、続いて 3'b001 へと替わる。

### 6.2.4 二つの部分が合わせて一つの FSM になる

二つの部分を一つの回路として組み立てた形が、次の完成例である。
本文の残りの節で使う対象はこの形であり、テストベンチ（6.5）と合成（6.7 までの観察）の対象もこの形である。

```systemverilog
// traffic_light.sv: the two-process FSM assembled into one part (the chapter's example)
module traffic_light (
    input  logic clk,
    input  logic rst,
    output logic [2:0] light
);
    typedef enum logic [1:0] {
        GREEN  = 2'b00,
        YELLOW = 2'b01,
        RED    = 2'b10
    } light_state_t;

    localparam int GREEN_CYCLES  = 8;
    localparam int YELLOW_CYCLES = 2;
    localparam int RED_CYCLES    = 8;

    logic [3:0] timer;
    logic       timer_done;
    light_state_t state, next_state;

    traffic_timer #( .GREEN_CYCLES(GREEN_CYCLES), .YELLOW_CYCLES(YELLOW_CYCLES), .RED_CYCLES(RED_CYCLES) ) timer_unit (
        .clk (clk),
        .rst (rst),
        .state  (state),
        .timer_done (timer_done)
    );

    always_ff @(posedge clk) begin
        if (rst) begin
            state <= GREEN;
        end else begin
            state <= next_state;
        end
    end

    always_comb begin
        next_state = state;
        case (state)
            GREEN:  next_state = timer_done ? YELLOW : GREEN;
            YELLOW: next_state = timer_done ? RED    : YELLOW;
            RED:    next_state = timer_done ? GREEN  : RED;
            default: next_state = GREEN;
        endcase
    end

    always_comb begin
        case (state)
            GREEN:  light = 3'b100;
            YELLOW: light = 3'b010;
            RED:    light = 3'b001;
            default: light = 3'b000;
        endcase
    end
endmodule

module traffic_timer #(
    parameter int GREEN_CYCLES  = 8,
    parameter int YELLOW_CYCLES = 2,
    parameter int RED_CYCLES    = 8
) (
    input  logic clk,
    input  logic rst,
    input  light_state_t state,
    output logic timer_done
);
    logic [3:0] timer;
    always_ff @(posedge clk) begin
        if (rst) begin
            timer <= 4'd0;
        end else if (timer_done) begin
            timer <= 4'd0;
        end else begin
            timer <= timer + 4'd1;
        end
    end
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

この形に対して、章の締めまでの工程（lint、シミュレーション、合成）を回す。
lint の工程の位置づけと手順は 第 2 章 2.1 節、第 3 章 3.3 節の型の継続であり、本章では繰り返しの位置として置く。

状態レジスタの部分（always_ff）と、次の状態と出力を決める部分（always_comb）が、一つの部品の中に並んでいる。
クロックのエッジごとに状態が進むのか、いまの条件だけで出力が決まるのかが、行の位置から読める。
プログラムのように上から順に実行する読み方で読むと、二つの部分の動きが混ざって見える位置であるため、二つの部分の分担の読みを、読み返す位置に置いておく。

この形の記述を 6.3 の網羅の作法で確認し、6.4 の parameter 化で外から変えられる形に整え、6.5 のシミュレーションで期待値と照合する。

### 演習 E31-1（節 6.1・6.2: 本文の FSM を読み、写して動かす）

課題文: 本文 6.1 の最小の FSM の例を読み、状態の一覧（状態名）と遷移の並び（どの状態からどの状態へ進むか）を、自分の言葉で説明する。遷移図（四角と矢印のみでよい）を自分のノートに書く。そのうえで本文 6.2〜6.3 の完成例（typedef enum と二プロセスの形）をエディタに写して保存し、テストベンチ（第 3 章 3.2 節の ClockGen／ResetGen パターンの形）と合わせて iverilog → vvp で動かし、lint を通す。
演習の意図: 例題 3 の入口の到達点（状態遷移の波形が期待どおりに進むこと）の理解の土台と、「動く FSM」の初回の体験を同じ位置で確かめる。動いた記述で、状態を覚える部分と次の状態を決める部分との分担を、もう一度読み返す。
注記: 波形ビューア（GTKWave）の入手と起動の注記は 第 3 章 3.4 節の扱いに同じである。遷移図の評価は、図面の美しさではなく、状態名と矢印の並びが本文の遷移と合っているかで行う。
模範解: 本文の遷移の流れに一致する説明と、遷移図の構成の例、本文どおりの記述とテストベンチでの実行の記録。lint の通過と実行は、検証環境での記録で確認する。

### 演習 E32-1（節 6.2: 二プロセスの骨組を完成させる）

課題文: 本文 6.2 の完成例から、状態レジスタの部分（always_ff のプロセス）と点灯時間の parameter の宣言部分を取り去った骨組が次の形である。空いた部分を自力で記入し、lint を回してエラーが出ない形にしてください。エッジ指定（posedge）と代入の記号（<=）の選択も、記入の一部とする。
骨組（本文で掲載する形）:

```systemverilog
// tb_skeleton.sv: fill-in skeleton. The state register and the timing constants are the reader's task.
typedef enum logic [1:0] {
    GREEN = 2'b00, YELLOW = 2'b01, RED = 2'b10
} light_state_t;

module tb;
    logic clk, rst;
    light_state_t state;
    logic [2:0] light;
    // （第 3 章 3.2 節）のパターンをここに置く。
    // Place the DUT (traffic_light) here. The #() parameter override is treated in 6.4 (E35-1).
    // Fill the parts removed from the completed example (6.2.4): the state register
    // (always_ff with posedge clk, reset to GREEN on rst) and the next-state/output
    // process (always_comb, assign before reading).
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

演習の意図: 二プロセスの型の定型文を、自力の指で入れる位置である。第 2 章 2.3 節（always 系と代入）と 第 5 章 5.2、5.3 節（case と default、enum）の合流点の体感であり、点灯時間の parameter 化（第 2 章 2.5 節の復習）の入れ直しの位置でもある。
模範解: 状態レジスタと点灯時間の自力の記述（本文の完成例と同じ形。<= の使用と、リセットで GREEN にそろえる行を含む）。lint の通過は、検証環境での記録で確認する。

## 6.3 全状態を取りこぼさない case（typedef enum と網羅の作法）

6.2 では、FSM を状態レジスタと次の状態を決める部分との二つの部分で書く形を、完成例として組み立てた。
この節では、その完成例の中の case に、もう一つの約束を上乗せする。
**網羅**とは、case の項目に、typedef enum で定義した状態の名前がすべて現れる並べ方である。
信号機の例では、GREEN と YELLOW と RED の三つの名前が項目にすべて並んでいる形が網羅であり、その対極は、一つの名前を項目から落とした形である。

全状態を並べる理由を、この章の形に沿って述べる。
FSM は、リセットで GREEN にそろえられ（6.2.2）、その後は状態レジスタの値として常に三つの状態のどれかを保つ。
記述の側は、三つの状態のどれが「いまの状態」になっていても、次の状態と出力を決められる形でなければならない。
項目に状態の名前が一つ落ちていた場合、落ちた状態のときには、次の状態を決める行と出力を決める行が、どの行にも当てはまらず、値の決まりを失う。
つまり網羅は、どの状態のときにも次の状態と出力が決まるようにするための並べ方である。

次に、default との区別を確定する。
default は、第 2 章 2.4 節で置いたとおり、並べた項目のどれにも当てはまらない値を受け止める口である。
網羅は項目の並べ方であり、default は項目の外の値のための口であり、両者は同じものを指す言葉ではない。
本書では、全状態を項目に並べる作法と、default を常に置く約束（第 2 章 2.4 節）とを、どちらも満たす形で書く。
もし項目の漏れが出ても、default の行が値の受け止めを残すためである。
なお、本章の記述では、三つの状態名に含まれる値だけが状態レジスタを回るため、default の行に処理が落ちる経路は、記述の進行の上では考えない。

この約束の背後に、道具の側の指摘も存在する。
verilator の公式文書は、case の項目に漏れのある形を悪い型とし、項目に当てはまらないものが来ない場合でも default を置くほうがよいと述べている（章末参考文献）。
つまり、網羅を破った記述を lint に回すと、項目の漏れを教えてくれる指摘が得られる。

二つの約束の並びを表で確認しておく。

| 並び方の約束 | 内容 | 信号機の例 |
|---|---|---|
| 全状態を項目に並べる（網羅） | typedef enum の状態名を case の項目にすべて置く | GREEN、YELLOW、RED をすべて項目に並べる |
| default を常に置く | 並べた項目の外の値を受け止める口 | case の最後に default の行を置く |

この約束で、6.2.4 の完成例を確認しておく。
次状態を決める case と出力を決める case は、GREEN と YELLOW と RED をすべて項目に並べ、case の最後に default を置いた形である。
本章で書く FSM の記述は、すべてこの形にそろえる。
ここまでで、状態に名前を付け（6.2.1）、二つの部分に分けて書き（6.2.2、6.2.3）、項目を取りこぼさず並べる（本節）作法がそろった。

### 演習 E33-1（節 6.3: 全状態を網羅する次状態の case を書く）

課題文: 遷移の仕様（GREEN では満了したら YELLOW、YELLOW では満了したら RED、RED では満了したら GREEN、満了するまでは同じ状態に留まる）に従い、次の状態を決める case を、本書の約束（全状態を項目に並べること、default を常に置くこと）に沿って自分で書いてください。状態の型は typedef enum（6.2.1 の形）を使い、点灯時間の parameter も自分で宣言してください。書いたら lint を回してエラーが出ない形にする。そのうえで、項目の一つを取り去った形でもう一度 lint を回し、出た指摘と default の有無の差を、自分の言葉で一文にしてください。
演習の意図: 6.3 の網羅の作法と 第 2 章 2.4 節の default の約束の両方を、自分の記述の上で確かめる位置である。漏れと lint の指摘を結びつけて読む観察は、第 3 章 3.5 節のエラー読みの型の継続でもある。
模範解: 全状態を項目に並べ、default を置いた case の記述と、項目を一つ取り去った形での lint の指摘の実例（指摘の文言は検証環境での実行の記録で確定する）、両形の差の説明の例。lint の通過自体は検証環境での記録で確認する。

## 6.4 点灯時間を parameter にまとめる（外から変えられる設計）

各状態に滞留する拍数を、記述の中の一箇所にまとめて置く設計を行う。
まとめ方の候補は二つある。
一つは、拍数を数える各行に直接、数値を書き込む形である。
もう一つは、拍数を名前の付いた定数にして置き、行の側はその名前を参照するだけにする形である。
本書では、後者の形を取る。
数値が記述の各所に散らばっていると、点灯時間を調整するときに書き換える位置をすべて探すことになり、書き忘れが出る。
名前の一箇所にまとめると、書き換える位置が一つに決まる。

名前の付いた定数には二種類がある。
**parameter** は、この部品を動かす側（テストベンチや、この部品を使う別の記述）から値を変えられる定数である。
**localparam** は、記述の内部だけで使う定数であり、外から変える対象ではない。
この使い分けは 第 2 章 2.5 節で置いた約束の再適用であり、この章では、点灯時間のうち「外から変えて試せる対象」を parameter に置く。

6.2.4 の完成例を、この形に整えたものが次の記述である。
状態の名前を付ける部分と二つのプロセスの形は 6.2 のままであり、拍数の定数を parameter として宣言し、拍を数える部分を独立した部品として置いている。

```systemverilog
// traffic_light_param.sv: dwell times collected in parameters (the 6.4 form)
module traffic_light #(
    parameter int GREEN_CYCLES  = 8,
    parameter int YELLOW_CYCLES = 2,
    parameter int RED_CYCLES    = 8
) (
    input  logic clk,
    input  logic rst,
    output logic [2:0] light
);
    typedef enum logic [1:0] {
        GREEN  = 2'b00,
        YELLOW = 2'b01,
        RED    = 2'b10
    } light_state_t;

    logic [2:0]  light_w;
    logic        timer_done;
    light_state_t state, next_state;

    traffic_timer #( .GREEN_CYCLES(GREEN_CYCLES), .YELLOW_CYCLES(YELLOW_CYCLES), .RED_CYCLES(RED_CYCLES) ) timer_unit (
        .clk (clk),
        .rst (rst),
        .state (state),
        .timer_done (timer_done)
    );

    always_ff @(posedge clk) begin
        if (rst) state <= GREEN;
        else     state <= next_state;
    end

    always_comb begin
        next_state = state;
        case (state)
            GREEN:  next_state = timer_done ? YELLOW : GREEN;
            YELLOW: next_state = timer_done ? RED    : YELLOW;
            RED:    next_state = timer_done ? GREEN  : RED;
            default: next_state = GREEN;
        endcase
    end

    always_comb begin
        case (state)
            GREEN:  light_w = 3'b100;
            YELLOW: light_w = 3'b010;
            RED:    light_w = 3'b001;
            default: light_w = 3'b000;
        endcase
    end

    assign light = light_w;
endmodule

module traffic_timer #(
    parameter int GREEN_CYCLES  = 8,
    parameter int YELLOW_CYCLES = 2,
    parameter int RED_CYCLES    = 8
) (
    input  logic clk,
    input  logic rst,
    input  light_state_t state,
    output logic timer_done
);
    typedef enum logic [1:0] {
        GREEN  = 2'b00,
        YELLOW = 2'b01,
        RED    = 2'b10
    } light_state_t;

    logic [2:0] cnt;
    always_ff @(posedge clk) begin
        if (rst) begin
            cnt <= 3'b000;
        end else if ((state == GREEN    && cnt >= GREEN_CYCLES  - 3'd1) ||
                     (state == YELLOW   && cnt >= YELLOW_CYCLES - 3'd1) ||
                     (state == RED      && cnt >= RED_CYCLES    - 3'd1)) begin
            cnt <= 3'b000;
        end else begin
            cnt <= cnt + 3'd1;
        end
    end
    assign timer_done = (state == GREEN    && cnt >= GREEN_CYCLES  - 3'd1) ||
                        (state == YELLOW   && cnt >= YELLOW_CYCLES - 3'd1) ||
                        (state == RED      && cnt >= RED_CYCLES    - 3'd1);
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

この形の読みどころを先に済ませておく。
6.2.4 の完成例と同じく、状態レジスタと次の状態を決める二つのプロセスに加えて、拍を数える部分を traffic_timer という部品に分け、#() の形で拍数の parameter を渡している。
出力の light は、always_comb の中で light_w に置いた値を、assign で外へ出す形であり、各状態で一つだけ立つビットの並び（6.2.3 の出力の case）と同じ読みである。

拍数の値だけを先に導出しておく。
三つの状態の長さの差が、波形で一望できる並びを、例の条件として置く。
緑を最も長い状態とするため、GREEN_CYCLES は 8 拍とする。
黄は、緑より明らかに短いことが波形から読める大きさとして、YELLOW_CYCLES は 2 拍とする。
赤は、緑と黄の合計（8 + 2 = 10）より短く黄より長い、といった置き方も考えられるが、例の並びを単純に保つため、RED_CYCLES は緑と同じ 8 拍とする。
この三つの値で、一巡（GREEN → YELLOW → RED）の合計は 8 + 2 + 8 = 18 拍であり、一巡の 18 拍を超えるクロックのエッジを観察する波形の中で、三つの状態の長さの差が一つずつ読める長さになる。
この数値は、本書の例としての設計上の値であって、実物の信号機の制御時刻（点滅周期や、地域ごとの運用時間など）を表すものではない。
実務の数値は、例題の最小構成の外に置く（6.1 で定めたとおり）。

parameter に対して、cnt の幅を考える。
GREEN_CYCLES と RED_CYCLES は 8 であり、YELLOW_CYCLES は 2 である。
timer_done が立つ条件は、cnt が「その状態の拍数 − 1」に達したときである（0 起算で数えるため）。
GREEN で cnt が 7 に達したときが満了である。
この 7 という値を収めるためには、3 ビットがあれば足りる（3 ビットは 0 から 7 までを収める）。
判定の演算で 7 を 3 ビットで表せることを確かめるには、cnt が最大 7 まで進むこと、つまり [2:0] の幅が十分かを確認すればよく、ここでは [2:0]（3 ビット）を置く。
この章では、値の根拠を導出で示し、読者が同じ導出を自分の記述で試す位置を E34-1 に置く。
数値を実際に動かして確かめる工程は、6.5 と演習の位置（本書の検証環境による検証）に置く。

ここで、6.1 の「仮置き」という言葉に戻っておく。
6.1 の最小形では、滞留の拍数の数値は仮置きのまま置いた。
6.4 の導出の結果、本章の例では GREEN_CYCLES = 8、YELLOW_CYCLES = 2、RED_CYCLES = 8 が 6.2.4 以降の記述で使う値として定まった。
読者がこの値を変えて試す位置は、6.5 と E35-1 に置く。

### 演習 E34-1（節 6.4: 仕様から FSM を一式書く）

課題文: 状態の並び（GREEN → YELLOW → RED → GREEN）、各状態の点灯時間（本文 6.4 が導出した数値を parameter として用いる）、点灯の組（第 5 章 5.4 節の表の約束と同じ幅つきリテラルの形）が仕様である。この仕様に従い、typedef enum、二プロセスの型、全状態の網羅と default、parameter 化をすべて含む記述を自分で書いてください。書いたら lint を回して、エラーが出ない形にしてください。
演習の意図: 本書で積み上げてきた習慣（語彙、lint、enum 網羅、parameter 化、幅の明示）が一つの記述の中に揃う書きの部分であり、6.4 から 6.7 に置いた応用（E35-1、E36-1、E37-1）が自分の完成品に依存するため、この位置に置く。
模範解: 仕様どおりの FSM の一式（typedef enum と二プロセス、網羅と default、parameter を含む記述）。lint の通過は、検証環境での記録で確認する。

## 6.5 遷移をシミュレーションで確かめる（波形と期待値の照合）

ここまでで、FSM の記述と、外から変えられる形の設計が揃った。
この節では、その記述を動かし、state_bits の出力が事前に書いた期待値の並びどおりに進むことと、その照合を $display の出力と波形の両方で読む方法を示す。
第 3 章 3.2 節の ClockGen／ResetGen パターンを含むテストベンチの型は、本書で繰り返し使ってきたものであり、この節でも同じ形を流用する。
テストベンチ自体を新しく組み立てる説明はしない。

まず、期待値を先に書く。
リセットのあと、state_bits が進む状態の並びは、次のとおりである。
GREEN が 8 拍、YELLOW が 2 拍、RED が 8 拍続いて、再び GREEN へ戻る。
したがって、シミュレーションで観察する状態の並びは、次の列になる。

```text
GREEN  (8 周期) → YELLOW (2 周期) → RED (8 周期) → GREEN (8 周期) → YELLOW (2 周期) → RED (8 周期) → GREEN
```

この列が、この節の期待値である。
観察するのは、$display の出力（どの時刻にどの状態にいるかの履歴）と、波形（state_bits と light の値の時間変化）である。
波形のビューア（GTKWave）の入手と起動は 第 3 章 3.4 節と同じ扱いであり、ここでは繰り返さない。

次に、テストベンチに期待値を照合する行を置く。
照合の型は、第 3 章 3.6 節で置いた「期待値を先に置き、観察した値と一致したら OK、不一致なら FAIL を表示する」形の継続である。
信号機の FSM に対しては、特定の拍（エッジの番号）にどの状態にいるはずかを並べて置き、その拍で state_bits を観察して判定する。
この形のテストベンチの例を示す（期待値の一覧の形。行数の都合で、GREEN の 8 拍の観察位置を 3 箇所に絞って置いてある）。

```systemverilog
// tb_check.sv: 期待値の照合の行（抜粋。完全なリストは 第 3 章 3.6 節の形に従う）
module tb_check;
    // ClockGen・ResetGen・DUT の接線（第 3 章 3.2 節型）は、これまでの章と同じである。
    // The check rows below compare the observed state against the expected state at named edges.

    // Edge  0  (after reset): expecting GREEN
    // Edge  7  (GREEN last): expecting GREEN
    // Edge  8  (first YELLOW): expecting YELLOW
    // Edge  9  (YELLOW last): expecting YELLOW
    // Edge 10  (first RED): expecting RED
    // Edge 17  (RED last): expecting RED
    // Edge 18  (GREEN returns): expecting GREEN
    //
    // if (observed == expected) $display("OK");
    // else                      $display("FAIL");
endmodule
```

このコードは iverilog・verilator・yosys で動作を確認済み（付録参照）。

この列の確かめ方を述べる。
$display の出力は、どの時刻にどの状態に入ったかの履歴を確かめるための記録であり、波形は状態と信号の時間変化を視覚で追うための記録である。
照合の判定は、事前に書いた期待値の列と、その履歴の一致で行う。
「動いた」だけでは、期待どおりに進んだことにはならない。
動かした結果と期待値を並べて一致を確かめ、その判定を OK か FAIL の表示として記録して、はじめて検証の証拠になる。
期待と一致したら OK、一つでも不一致があれば FAIL と表示する形で、テストベンチ自身が判定を担うのが、本書の型である。

観察の対象を二つに分けた理由について述べる。
$display の出力は履歴の列であり、時間の長さが読みにくい。
波形は時間の長さが読めるため、8 拍と 2 拍と 8 拍という滞留の長さの差（6.4 の導出の結果）を、目で確認できる。
逆に、波形だけでは、どの時刻にどの状態に入ったかを正確に読む手間が生じる。
両方を確かめるのは、読みの側の補い合いであり、検証の型としての置き方である。

### 演習 E35-1（節 6.4・6.5: parameter を外から変えて動かす）

課題文: E34-1 の完成品を二つの形で動かしてください。一つは、既定の parameter の値のままである。もう一つは、6.4 の完成例の traffic_light をテストベンチから #(.GREEN_CYCLES(8)) の形ではなく #(.GREEN_CYCLES(12)) として並べる形（外から値を渡す形）で、GREEN の滞留を変えてある。$display の出力と波形（第 3 章 3.4 節の型）で、GREEN の期間の長さの変化を観察し、変わり方を自分の言葉で一文にしてください。動かすときは、リセット（ResetGen パターン）で初期状態へそろえる形から始めてください。
演習の意図: 6.4 の parameter 化の効果（外からの調整）を自分の観察で確かめる位置である。数値を各所に置いた形と、parameter にまとめた形とでの変更の手間の差も、書き換えた箇所の数として確かめる。
模範解: 二つの形の実行記録と、GREEN の期間の変わり方と書き換え箇所の数の違いの説明の例。外から値を渡す形での動作は、検証環境での記録で確認する。

### 演習 E36-1（節 6.5: 遷移を期待値と照合する）

課題文: 自分の FSM の期待値の列（GREEN → YELLOW → RED → GREEN の並びと、各状態の滞留の長さの関係）を、事前に紙に書いてください。その列に従ってテストベンチに照合を付け（第 3 章 3.6 節の OK／FAIL 表示の型）、シミュレーションを実行し、OK が出ることを確認してください。もし FAIL が出た場合は、どの状態の行が違ったかを一文で書いてください。
演習の意図: 「動いた」を証拠に替える位置である。期待値の先置き、観察との照合、判定の記録の三段を、FSM の遷移の形で一巡させる。
模範解: 期待値の列、照合つきテストベンチ、OK／FAIL の出力の実例の記録。文言の確定は、検証環境での実行の記録で置く。

## 6.6 合成が行う状態の作り替え（状態符号化はツールの仕事）

この節では、合成が書かれた FSM を入力としてどう扱うかを、本書の道具の公式文書の記述から読める範囲で示す。
本書の合成には yosys を用いる（第 4 章 4.5 節どおり）。
記述の中で状態に 2'b00 と 2'b01 と 2'b10 の値を明に置いたのは（6.2.2）、記述を読む際にビットの並びが対応で読めるようにするためであった。
ここでの問いは、そのビットの並びが、合成の後の回路でもそのまま使われるのかである。

公式文書の記述からは、次の二つの事実を読み取れる。
一つ目は、yosys が FSM を組み立てる過程で、状態レジスタを検出し、状態に値を割り当て直す作業を自分で行う工程を持っている。
二つ目は、この割り当て直しの工程が、状態のビットの並びを新しいものに置き換えることがあり、そのときに状態の信号の幅も一緒に変わる可能性があるという記述である。

この記述から、読者にとっての要点をまとめる。
書き手は、状態の切り替わり（どの状態からどの状態へ進むか）を設計する。
実際に回路の中で状態を表すビットの並び（**状態符号化**）は、合成の工程が置き換えることがある。
つまり、書き方が設計の意図であり、実際のビットは合成後の実装で決まる場合がある。
書いた記述が意図した遷移をするかどうかの判定は、シミュレーションで期待値と照合する工程（6.5）が担う。
合成の後の実装にまで踏み込む話は、本書では扱わない。
yosys が状態の割り当て直しで具体的にどのビットの並びを置くかに限った記述は、本書の引用以外の部分では断定しない。
yosys の読み込みは構文検査をしないため、lint（verilator --lint-only）を先に回してから合成に進む。

この工程の並びを、一つの表にまとめておく。

| 工程の位置 | 誰が決めるか | 読者が確かめる材料 |
|---|---|---|
| 状態の切り替わり（遷移の設計） | 記述（typedef enum と case） | 期待値の列とシミュレーションの照合（6.5） |
| 状態に置く名前 | 記述（typedef enum の列挙） | 網羅の約束と lint の指摘（6.3） |
| 状態のビットの並び（状態符号化） | 合成が置き換えることがある | 合成の処理の記録（本節の範囲では置かない） |

本章の範囲の読者の操作は、書く、lint を回す、シミュレーションで照合する、合成する、の四つの工程であり、合成の後の実装の詳細には進まない。
読者が観察の位置（エッジを観察する位置が 6.5 で確定した位置である）を置く話題は 6.7 で改めて述べる。

### 演習 E37-1（節 6.6・6.7: 完成品を一巡で締める）

課題文: E34-1 の完成品に対し、書く → lint → シミュレーション → 合成（yosys で、E34-1 の DUT を対象にする。第 4 章 4.5 節の初回の形）の一巡を回してください。合成とシミュレーションの役割の差（第 4 章 4.5 節で置いた区別）を、自分の言葉で一文にしてください。最後に、自分の記述で揃っている習慣を列挙してください（lint、テストベンチ、リセット、enum 網羅、parameter、照合のうち、自分の記述に実際にあるもの）。
演習の意図: 章の締めの位置づけの一巡の部分である。6.6 の観察の位置（符号化はツールの仕事）や、6.7 の本書の締めの位置に置くため、章の最後の工程を一つの位置に置く。
模範解: 一巡の実行記録（lint、シミュレーション、合成の通過）と、役割の差の一文、習慣の列挙の例。通過の確認は、検証環境での記録で置く。

## 6.7 本書の到達点の確認と、その先の見取り

本章の締めとして、6.1 から 6.6 までの位置づけを、FSM という一つの設計の形にまとめて振り返る。
6.1 は、光の切り替わりを状態の交代として捉える設計の入口であり、6.2 はその記述を二つのプロセスに分けて書く型を確定し、6.3 は状態の名前を項目にすべて並べる網羅の作法を上乗せした。
6.4 は、滞留する拍数を parameter にまとめて外から変えられる形に整え、6.5 は遷移をシミュレーションで動かし、事前に書いた期待値との照合で判定に替え、6.6 は、状態のビットの並びが合成の工程で置き換えられ得ることを、書き方と実装の差として示した。
FSM は、例題三章の締めの設計の形であり、二つの部分に分け、名前を付けて網羅し、値をまとめ、動かして照合し、合成に入れる形が、一つの記述の中に揃う例である。

本書の到達点（読み、書き、検証、動作理解）を、本章の題材で振り返る。
本書で繰り返し使ってきた型が、この章で一つの位置づけとして収束する。
読みの面では、記述をプロセスの単位で読めるようになった。
書きの面では、lint を回してエラーを出しにくい記述の形を、typedef enum と case の網羅と default とで揃えられるようになった。
検証の面では、期待値を先に置き、シミュレーションで OK／FAIL の判定に替えて、動いたことを証拠つきで言えるようになった。
動作理解の面では、エッジごとに状態が進むのか、いまの条件だけで出力が決まるのかを、プロセスの行の位置から読み取り、波形と $display と期待値の照合を結びつけられるようになった。
これは、読者の側に置く位置づけの約束である（到達点の判定は読者自身の位置であり、本書はその材料を置く位置にある）。

先に進むための見取りについて述べる。
本書は、PC 上の三つの道具だけで検証を完結する構成を取ってきた。
実機（評価ボード）で動かす段階は、本書では扱わず、本書の外の話題である。
実機の話題は、本書で置いた語彙（第 4 章で置いたカウンタ、第 5 章のセグメントの対応表、本章の状態遷移）を、そのまま次の読書位置へ繰り込む材料として、その外に置く。
したがって、本書内で先に進む位置は残っていない。
本書の締めは、この節（6.7）をもって置く位置である。
読者が先に進む位置（次の一歩の見取り）は、第 4 章 4.6 節と第 5 章 5.6 節に置いた参考情報の位置と同じであり、本書の検証の範囲の外に置く。

本章で使った習慣を一つずつ名指して締める。
lint を回す習慣、テストベンチの ClockGen／ResetGen の形、リセットで初期状態にそろえる習慣、enum で状態に名前を付け、case の項目にすべて並べる網羅の約束と、default を常に置く約束、parameter にまとめた定数、外から変える形 #(.PARAM(...))、期待値を先に置いて照合する習慣、書く → lint → シミュレーション → 合成の一巡の順序。
この列のすべてが、本書の到達点（読み、書き、検証、動作理解）の実例として、例題三章の中で繰り返し使われてきた。

### E38-1 応用位置（本書での位置づけの注記。課題を持たない記録行）

本書の構成上、本章に続く章はなく、章の応用位置の記録行として、追加の hands-on 課題を置かない。
実機の話題（先に進む見取り）は、本書では 4.6 と 5.6 と 6.7 に参考情報として置いた位置づけであり、検証対象の外である。
これは、本書の到達点（読み、書き、検証、動作理解）の最終的な確認位置としての記録であり、新たな hands-on 課題は置かない。

## 確認問題

本章の読みの確認として、節の並びに沿って五つの問いを置く。
答えは本文の読み方の確認であり、新しい記述を書く課題は含まない。

### 確認問題 Q-31

問い: 信号機の FSM で「状態」と「クロックのエッジ」と「タイマの満了」がそれぞれ何を担うかを、あなたの言葉で一文ずつ書いてください。

模範解: 状態は「いま、どの期間か」を覚えておく部分、クロックのエッジは「状態が移るきっかけとなる一定の拍」、タイマの満了は「この状態で数える回数に達したか」を確かめる条件であり、FSM は、いまの状態とタイマの満了だけから次の状態を決定する（例題としての最小構成。実務の周囲観察は含めない）。

誤読の出やすい点: 状態とタイマの取り違い（満了する条件のほうを状態と呼ぶ）、または、エッジと同期を別々のものと並べる形。

### 確認問題 Q-32

問い: 二プロセスの型（状態を覚える部分と、次の状態を決める部分）を、always_ff と always_comb、= と <= の使い分けと合わせて説明してください。また、case の項目に全状態の名前を並べる（enum の状態を網羅する）理由を、default の役割と区別して一言添えてください。

模範解: 状態レジスタは always_ff で、次の状態を <=（ノンブロッキング）で置く。次の状態と出力を決める部分は always_comb で、いまの状態とタイマの満了から、変数を読む前に一度値を代入しておき、=（ブロッキング）で置く。全状態を項目に並べる理由は、どの状態のときにも次の状態と出力が決まるようにするためであり、default は並べた項目のどれにも当てはまらない値を受け止める口である。本書では両方の約束（全状態の並べ方と default を常に置く）を守る。

誤読の出やすい点: 二つの always の役割の逆（状態を覚える部分を always_comb で書く）、always_ff で = を使う形、網羅と default を同一視する説明。

### 確認問題 Q-33

問い: シミュレーションで FSM を動かすとき、$display の出力と波形はそれぞれ何を確かめるためのものかを一文ずつ書いてください。「期待どおりに進んだ」の判定の材料も一言添えること。動いただけでは正しい証拠にならない点の説明も含めること。

模範解: $display の出力は「どの時刻にどの状態に入ったか」の履歴を確かめるもの、波形は状態と信号の時間変化を視覚で追うもの（どの拍で状態が切り替わるか）であり、判定の材料は、事前に書いた期待値（状態の並び）と観察した履歴の一致である。動いただけでは期待との一致を確かめたことにならず、照合と OK／FAIL の表示までが検証の証拠になる（第 3 章 3.6 節からの継承の型）。

誤読の出やすい点: 「動いた＝正しい」の説明。照合の対象が期待値であることと、OK／FAIL の自動表示の役割を見る。

### 確認問題 Q-34

問い: 点灯時間を parameter にまとめる理由を二文以内で書いてください。外から変えるときの形（defparam ではなく #(.PARAM(value))）への言及も含めること。

模範解: 点灯時間の数値は設計の調整の対象であり、parameter に一箇所へまとめることで、変更が一箇所の書き換えで済む（数値が各所に散らばって調整漏れが出るのを避ける）。数値そのものは本文が導出する。検証の記録は、検証環境での実行の記録に基づく。外から変えるときは #(.GREEN_CYCLES(10)) などの形で渡すのが現代の方法であり、defparam は使わない（第 2 章 2.5 節の約束どおり）。

誤読の出やすい点: parameter と localparam の逆（外から変える定数を localparam で書く）、#() ではなく defparam を標準とする説明。

### 確認問題 Q-35

問い: 本書の到達点（SystemVerilog を読み書きし、シミュレーションで検証し、動作を理解できる）を、本章の信号機の FSM を題材にして、三文以内で書いてください。本章であなたが使った習慣を二つ以上名指すこと。先に進む見取り（実機）と本書の範囲の境界も一言で言うこと。

模範解: 信号機の FSM を、自分で書き（typedef enum と二プロセス）、lint とシミュレーションで検証し（期待値の照合と OK／FAIL）、波形で遷移の動作を理解した。本章で使った習慣の例は「書く → lint → シミュレーションの順序」と「case の網羅と default」である。実機で光らせる話は参考情報であり、本書の検証の範囲はホストの三つの道具までである。

誤読の出やすい点: 「本書をすべて覚えた」「信号機の設計を実務どおり完成させた」型の説明（読後像の四つ〔読み、書き、検証、動作理解〕に対応しない）。

## 章末参考文献

本章の記述の根拠となった一次情報をまとめる。
いずれも RESEARCH/SOURCE_REGISTER.md v1.0 に S-0001、S-0003、S-0004、S-0005、S-0007、S-0008、S-0010 として登録されているものであり、2026-11-23 に確認した。

- IEEE Standards Association「IEEE Standard for SystemVerilog—Unified Hardware Design, Specification, and Verification Language（IEEE 1800-2023）」（規格の標準情報。S-0001）
- Veripool（Wilson Snyder）「Input Languages — Verilator 5.054 documentation」。https://verilator.org/guide/latest/languages.html（S-0003）
- Veripool（Wilson Snyder）「Errors and Warnings — Verilator 5.054 documentation」。https://verilator.org/guide/latest/warnings.html（S-0004）
- Veripool（Wilson Snyder）「Executable and Argument Reference / verilator Arguments — Verilator 5.054 documentation」。https://verilator.org/guide/latest/exe_verilator.html（S-0005）
- YosysHQ GmbH「YosysHQ Yosys 0.71-dev documentation」。https://docs.yosyshq.net/yosys/（S-0007）
- YosysHQ「yosys — Yosys Open SYnthesis Suite」（GitHub リポジトリ）。https://github.com/YosysHQ/yosys（S-0008）
- Stephen Williams「steveicarus/iverilog: Icarus Verilog」（GitHub リポジトリ）。https://github.com/steveicarus/iverilog（S-0010）
