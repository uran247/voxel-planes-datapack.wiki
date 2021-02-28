## .weapon
|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|weapon|||compound|o|武器についての情報を保存|
||current-weapon-index||int|o|現在選択しているweapon-listの配列番号|
||weapon-list||array|o|現在装備している武器のリスト|
|||data|compound|o|武器のステータス|

## .weapon.weapon-list[].data{type:gun}
|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|data|||compound|o|武器のステータス|
||name||string|o|武器の名前|
||type||string|o|武器の種類|
||size||string|o|武器の口径|
||max-ammunition||int|o|最大弾薬数|
||current-ammunition||int|o|現在弾薬数|
||max-cooltime||int|o|最大再発射待機時間|
||current-cooltime||int|o|現在再発射待機時間|
||max-reload||int|o|弾薬が0になったときのリロード時間|
||current-reload||int|o|現在のリロード完了までの時間|
||tracer||string|o|曳光弾の色|
||damage||int|o|ダメージ量|
||speed||int|o|弾速[0.1block/tick]|
||bullets||array|o|各弾薬の情報を格納する配列|
|||offset|int array|o|機体中心を原点にした発射位置座標[x,y,z]|
