* util:fix-missing-entity
  * UUID配列にforeach実行に変更
* plane:controll/weapon/switch-weapon
  * itemコマンドを使ってシュルカーボックスを使わずオフハンドのアイテムをメインハンドに戻すようにする
* item:plane2item/plane2item
  * 飛行機召喚時に飛行機名をエンティティ個別ストレージに保存
  * このfunction実行時に飛行機名をエンティティ個別ストレージから取り出し名前を引数にitem:plane2item/plane2item-individual-plane実行
* plane:move/plane-move/set-base-accelerate
* plane:move/plane-move/set-base-resistance
* plane:move/plane-move/flying/set-max-yaw
* plane:move/plane-move/flying/set-max-pitch
* function util:fill-angle-gap
  * 返り値をreturn run scoreboard players getで返す
* plane:move/plane-move/flying
  * スコア分TP部分を別functionに切り出す
  * 切り出した先で^ ^ ^$(vp.speed)分TP
* plane:position/position-individual
  * 飛行機召喚時に飛行機名をエンティティ個別ストレージに保存
  * このfunction実行時に飛行機名をエンティティ個別ストレージから取り出し名前を引数にitem:plane2item/plane2item-individual-plane実行
* plane-data:d3a/xxx-position
  * 飛行機召喚時に座標をエンティティ個別ストレージに保存
  * このfunction実行時に座標をエンティティ個別ストレージから取り出しTPの値に座標を代入
* plane:position/util/calc-displacement
* plane:position/calc-offset
* plane:position/util/move-parts
* plane-data:util/gun-set-position
* plane:weapon/use-weapon/use-bomb
* plane:weapon/use-weapon/use-rocket
* plane:weapon/use-weapon/use-torpedo
* plane:weapon/use-weapon/use-ir-missile
  * マクロでストレージの値分向き相対TPに変更
* (マクロ化するとコマンド実行回数が増えるので保留)plane:weapon/util/check-ground/step1
  * マクロを使った再帰にする
  * ^ ^ ^$(dist)分実行座標をずらし、$(dist)/2の値を再帰functionに渡す、引数で渡ってきた数値が1未満なら終了
* plane:weapon/util/calc-droptime
  * 再帰部分をwhileループにする
* plane:weapon/util/ir-search-target
  * ロックオン範囲をマクロで可変にする
  * エンティティの向きが機体に対して±30度以内か判定の±30度をマクロで可変にする
* plane:weapon/util/summon-bullet
  * armor_standをitem_displayにする
* plane:weapon/use-weapon/use-bomb
* plane:weapon/use-weapon/use-rocket
* plane:weapon/use-weapon/use-torpedo
* plane:weapon/use-weapon/use-ir-missile
  * 土台用AECを廃止
* plane:equip/equip-manager
  * 飛行機召喚時に飛行機名をエンティティ個別ストレージに保存
  * このfunction実行時に飛行機名をエンティティ個別ストレージから取り出し名前を引数にplane-data:*/*-equip実行
* plane:weapon/change-current-weapon
  * current-weapon変更のところをマクロでindex直接指定にする
* weapon:gun/move
  * 11:data modify entity @s Posしてたところをスコア分TPに変更
* weapon:gun/damage/damage
  * damageコマンドを使うように修正、そのために非プレイヤーentityも受ける予定のダメージを合算してtick最後に食らわせるように変換する
* weapon:gun/gun-manager
  * 曳光弾のモデル表示部分をカラーコードを直接代入にする