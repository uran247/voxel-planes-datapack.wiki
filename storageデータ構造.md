# oh_my_dat: _[-4][-4][-4][-4][-4][-4][-4][-4]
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
||type||string|o|武器の種類[gun]|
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
|||type|string|o|爆弾の種類[normal,thermobaric,cluster,bunker-buster,incendiary]|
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
|||kind|string|o|ロケットの重量、単位付きの数値文字列|
|||weight|int|o|ロケットの重量[kg]|
|||type|string|o|ロケットの種類[normal,fuse]|
|||damage|int|o|ロケットの最大ダメージ|
|||acc-cor|int|o|ロケット装備時の加速度減少量|
|||pitch-cor|int|o|ロケット装備時のピッチ速度減少量|
|||yaw-corr|int|o|ロケット装備時のヨー速度減少量|
|||cmd|int|o|ロケットのCustomModelData|
|||launched-cmd|int||ロケット発射後のCustomModelData|

## .weapon.weapon-list[].data{type:ir-missile}
|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|data|||compound|o|武器のステータス|
||name||string|o|武器の名前|
||type||string|o|武器の種類|
||max-ammunition||int|o|最大弾薬数|
||current-ammunition||int|o|現在弾薬数|
||max-reload||int|o|弾薬が0になったときのリロード時間|
||current-reload||int|o|現在のリロード完了までの時間|
||target-uuid||int array||ターゲットのUUID|
||missiles||array|o|各爆弾の情報を格納する配列|
|||offset|double array|o|機体中心を原点にした懸架位置座標[x,y,z]|
|||kind|string|o|ミサイルの重量、単位付きの数値文字列|
|||weight|int|o|ミサイルの重量[kg]|
|||type|string|o|ミサイルの種類[ir]|
|||damage|int|o|ミサイルの最大ダメージ|
|||cmd|int|o|ミサイルのCustomModelData|
|||launched-cmd|int||ミサイル発射後のCustomModelData|
|||turn-rate|float|o|ミサイルの旋回速度[degree/s]|
|||max-speed|float|o|ミサイルの最大速度[tick/s]|
|||seeker-sight-chord|float|o|シーカーの視界をn度とした時の半径1,角度nの円弧の弦の長さ(視界内にエンティティがいるかの確認に使用)|
|||missile-target-angle-chord|float|o|ミサイルが検出可能な標的との角度をn度とした時の半径1,角度nの円弧の弦の長さ(標的の熱源が見えるかの確認に使用)|

## voxel-planes:plane plane-name.plane-data
|項目名||||型|必須|概要|
|-|-|-|-|-|-|-|
|plane-type| | | |string|o|航空機の種類[fighter,bomber,attacker]|
|tier| | | |int|o|航空機のtier[1-7]|
|flight-model| | | |compound|o|飛行ステータス|
||weight| | |int|o|航空機の重量[kg]|
||energy-loss-rate| | |double|o|旋回時の抵抗上昇率|
||speed| | |compound|o|飛行機の速度データ|
|||max-speed| |int|o|最高速度[km/h]|
|||cruise-speed| |int|o|巡航速度[km/h]|
|||climb-rate| |int|o|上昇率[m/s]|
|||stall-speed| |int|o|失速速度[km/h]|
||engine| | |compound|o|エンジンパラメータ|
|||type| |string|o|エンジンの種類[recipro,jet,rocket]|
|||horse-power| |int| |レシプロエンジンの出力[馬力]|
|||thrust| |int| |ジェットエンジンの推力[kgf]|
|||number| |int|o|エンジンの数|
||turn-rate| | |compound|o|旋回パラメータ|
|||pitch| |float|o|ピッチ速度[degree/s]|
|||yaw| |float|o|ヨー速度[degree/s]|
|||roll| |float|o|ロール速度[degree/s]|
|model-data| | | |compound|o|飛行機のCMD|
||body| | |compound|o|機体のCMD|
|||parking-cmd| |int|o|駐機時のCMD|
|||rolling-cmd| |int|o|滑走時のCMD|
|||flying-cmd| |int|o|飛行時のCMD|
||landing-pitch| | |float|o|駐機時のピッチ角|
||scale| | |float array|o|item_displayのスケール|
||right-wing| | |compound| |右主翼のCMD、機体モデルを分割した場合使用|
||left-wing| | |compound| |左主翼のCMD、機体モデルを分割した場合使用|
||tail| | |compound| |機体後部のCMD、機体モデルを分割した場合使用|
|hp| | | |compound|o|飛行機のパーツHP|
||engine| | |double|o|engineのパーツHP|
||body| | |double|o|bodyのパーツHP|
||aileron| | |double|o|aileronのパーツHP|
||elevetor| | |double|o|elevetorのパーツHP|
||radder| | |double|o|radderのパーツHP|
|hitbox| | | |compound|o|飛行機のパーツのデータ|
||parts-name| | |compound|o|飛行機のパーツの名前[engine,body,aileron-r,aileron-l,elevator-r,elevator-l,radder,cockpit]|
|||offset| |array|o|機体中心を原点にしたパーツの位置座標[x,y,z]|
|||size| |int|o|パーツの当たり判定の大きさ(0-126)|
|||max-hp| |double|o|パーツの最大HP(0-1024)|

## .status
|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|parts-name|||compound|o|飛行機のパーツの名前[engine,body,aileron-r,aileron-l,elevator-r,elevator-l,radder,cockpit]|
||size||int|o|当たり判定の大きさ(0-126)|
||offset||array|o|機体中心を原点にしたパーツの位置座標[x,y,z]|
||max-hp||double|o|パーツの最大体力|
||hp||double|o|パーツの現在体力|

## .ai
AI航空機のデータを保存

|項目名|||型|必須|概要|
|-|-|-|-|-|-|
|waypoints|||array||飛行経路の座標リスト保存|
||Pos||double array||目標座標|
||current-waypoint||boolean||現在の目的座標であることを示すフラグ|
|current-waypoint-index|||int||現在の目的地がwaypointsの何番目かを示す|
