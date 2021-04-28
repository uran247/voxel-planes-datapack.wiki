## .weapon
武器データを保存する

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
||speed||double|o|弾速[block/tick]|
||bullets||array|o|各弾薬の情報を格納する配列|
|||offset|double array|o|機体中心を原点にした発射位置座標[x,y,z]|

## .weapon.weapon-list[].data{type:bomb}
|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|data|||compound|o|武器のステータス|
||name||string|o|武器の名前|
||type||string|o|武器の種類|
||max-ammunition||int|o|最大弾薬数|
||current-ammunition||int|o|現在弾薬数|
||max-reload||int|o|弾薬が0になったときのリロード時間|
||current-reload||int|o|現在のリロード完了までの時間|
||bombs||array|o|各爆弾の情報を格納する配列|
|||offset|double array|o|機体中心を原点にした懸架位置座標[x,y,z]|
|||kind|string|o|爆弾の重量、単位付きの数値文字列|
|||weight|int|o|爆弾の重量[kg]|
|||type|string|o|爆弾の種類|
|||damage|int|o|爆弾の最大ダメージ|
|||acc-cor|int|o|爆弾装備時の加速度減少量|
|||pitch-cor|int|o|爆弾装備時のピッチ速度減少量|
|||yaw-corr|int|o|爆弾装備時のヨー速度減少量|
|||cmd|int|o|爆弾装のCustomModelData|

## .weapon.weapon-list[].data{type:rocket}
|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|data|||compound|o|武器のステータス|
||name||string|o|武器の名前|
||type||string|o|武器の種類|
||max-ammunition||int|o|最大弾薬数|
||current-ammunition||int|o|現在弾薬数|
||max-reload||int|o|弾薬が0になったときのリロード時間|
||current-reload||int|o|現在のリロード完了までの時間|
||rockets||array|o|各爆弾の情報を格納する配列|
|||offset|double array|o|機体中心を原点にした懸架位置座標[x,y,z]|
|||kind|string|o|爆弾の重量、単位付きの数値文字列|
|||weight|int|o|爆弾の重量[kg]|
|||type|string|o|爆弾の種類|
|||damage|int|o|爆弾の最大ダメージ|
|||acc-cor|int|o|爆弾装備時の加速度減少量|
|||pitch-cor|int|o|爆弾装備時のピッチ速度減少量|
|||yaw-corr|int|o|爆弾装備時のヨー速度減少量|
|||cmd|int|o|爆弾装のCustomModelData|

## voxel-planes:plane plane-name.plane-data
|項目名||||型|必須|概要|
|-|-|-|-|-|-|-|
|plane-type| | | | | | |
|tier| | | | | | |
|flight-model| | | | | | |
||weight| | | | | |
||energy-loss-rate| | | | | |
||speed| | | | | |
|||max-speed| | | | |
|||cruise-speed| | | | |
|||climb-rate| | | | |
|||stall-speed| | | | |
||engine| | | | | |
|||type| | | | |
|||horse-power| | | | |
|||thrust| | | | |
|||number| | | | |