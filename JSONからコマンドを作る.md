JSONの情報から `json2commands.py` を利用することでコマンド群を自動生成できます。

## JSONの置き場所
JSONファイルは `input` に配置してください。  
配置されたすべれのJSONファイルについて処理が行われます。  
ifsを使用する場合は指定したパスに条件分岐用のコマンドをmcfunction形式で配置してください。  

## 実行コマンド
`json2commands.py` が見えるフォルダで実行します。  
```bash
python3 json2commands.py
```

## 結果
正常に実行された場合、入力されたファイルと出力されたファイルが表示されます。  
出力はデフォルトでcommandフォルダに入力ファイルごとに出力されます。  
出力ファイル名は入力ファイル名を引き継ぎます。  

### 実行ログの例
```bash
input/example.jsonを読み込みました。  
command/example.mcfunctionに出力を行いました。  
```

### 入力ファイルの例
input/example.json
```json
{
    "name_color": "#ede353",
    "text_color": "#faf8de",
    "name": "ムキムキのお兄さん",
    "texts": {
        "シーン１": [
            "おお",
            "石のボタンを持ってきたのか",
            "ありがとよ"
        ],
        "シーン２": [
            "おまえ..",
            "オークのボタンを持ってるけど",
            "ほしいのは石のボタンなんだよなぁ..."
        ],
        "シーン３": [
            "あー",
            "アカシアのボタンじゃないんすよ"
        ],
        "シーン４": [
            "ねえ君",
            "暇なら、石のボタンを持ってきてくれないか？"
        ]
    },
    "ifs": "input/example.mcfunction",
    "ID": "test_npc",
    "profession": "weaponsmith",
    "biome": "taiga"
}
```
input/example.mcfunction
```mcfunction
# !シーン１ 
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run clear @p stone_button 0

# !シーン２
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run clear @p oak_button 0

# !シーン３
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run clear @p acacia_button 0

# !シーン４
help
```

### 実行結果の例
各シーンの最後にはNPCの前にボタンを再配置するコマンドが追加されます。

```mcfunction
#region [meta] プログラムが使用するメタデータゾーン
## !ID=test_npc
#endregion

#region [etc] こまごまとしたコマンドゾーン (mcf2のプログラム類で処理されません)
## 召喚コマンド
summon villager ~ ~ ~ {Invulnerable: 1b, NoAI: 1b, CustomName: '[{"text":"[","color":"#ede353"},{"text":"ムキムキのお兄さん","color":"white"},{"text":"]","color":"#ede353"}]', VillagerData: {profession: "minecraft:weaponsmith", type: "minecraft:taiga"}, Offers: {}}
#endregion

#region [if] 条件分岐ゾーン (上から順に条件コマンドの結果が真なら該当のシーンのみが再生されます helpコマンドは常に真を表します)
## !if=シーン１
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run clear @p stone_button 0
## !if=シーン２
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run clear @p oak_button 0
## !if=シーン３
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run clear @p acacia_button 0
## !if=シーン４
help
#endregion

#region [scene] 会話シーンコマンドゾーン
## !scene=シーン１
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"おお","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"石のボタンを持ってきたのか","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"ありがとよ","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] rotated ~ 0 run setblock ^ ^ ^1 acacia_button[face=floor]
## !scene=シーン２
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"おまえ..","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"オークのボタンを持ってるけど","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"ほしいのは石のボタンなんだよなぁ...","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] rotated ~ 0 run setblock ^ ^ ^1 acacia_button[face=floor]
## !scene=シーン３
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"あー","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"アカシアのボタンじゃないんすよ","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] rotated ~ 0 run setblock ^ ^ ^1 acacia_button[face=floor]
## !scene=シーン４
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"ねえ君","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] run tellraw @a[distance=..10] ["", {"text":"<","color":"#ede353"}, {"text":" ムキムキのお兄さん "}, {"text":">  ","color":"#ede353"} ,{"text":"暇なら、石のボタンを持ってきてくれないか？","color":"#faf8de"}]
execute at @e[type=villager, name="[ムキムキのお兄さん]", distance=0.., limit=1] rotated ~ 0 run setblock ^ ^ ^1 acacia_button[face=floor]
#endregion
```