CORNPULSE: Arena Survival
Version: CORNPULSE Version 0.96 (2026-12-27)
Made and distributed by Fields Food
https://www.youtube.com/channel/UCO9s2_k1KMrGFU9SdpybE3Q

------------------------------------------------------------
Read me first
------------------------------------------------------------
 - If you run into trouble, see Troubleshooting.html.

------------------------------------------------------------
Contents
------------------------------------------------------------
  1. About this game
  2. System requirements (guide)
  3. Installing and starting
  4. The first start
  5. Controls and how to play
  6. Graphics quality and performance
  7. Where saves and settings are kept
  8. Uninstalling
  9. Troubleshooting
 10. Streaming, videos and screenshots
 11. Terms of use and licenses
 12. Contact and bug reports
 13. Health and safety
 14. About ReShade (no-reshade version)
 15. Credits

------------------------------------------------------------
1. About this game
------------------------------------------------------------
 "CORNPULSE: Arena Survival" is an original "PvE vegetable-zombie FPS" inspired by
 the portals of "Splitgate" and the high-speed movement of "EMPULSE".

 It is a game made solo by Fields Food, the (self-proclaimed) first content creator of 1047 Games.
 (Reference URL) https://youtu.be/3Ab4uSWG3GA

 - This game is free. Any page asking for money, or any copy sold somewhere else, is not official.
   * Official download sites: GitHub and BOOTH (both free, 0 yen).
   * The official links are in the description of the CORNPULSE video on the developer's YouTube channel.

 - The game works offline. No account is needed.
   The game never sends your information or play records anywhere.
   The game does not connect to the internet (no multiplayer, no automatic updates, no telemetry).
   * On PCs with an NVIDIA GPU, a part of the NVIDIA driver (nvngx_update.exe) may connect to
     NVIDIA's servers for about 15 seconds when the game starts, to check for updates to DLSS and
     other NVIDIA features. This also happens when DLSS is off. It is done by the NVIDIA driver, not by the game.

------------------------------------------------------------
2. System requirements (guide)
------------------------------------------------------------
 - OS: Windows 11 (64-bit). Windows 10 is not supported.
 - GPU: one that supports DirectX 12. DirectX 11 is not supported.
     NIGHTMARE (very heavy) graphics: GeForce RTX 5070 or better is assumed
 - Disk space: about 0.8 GB (after extracting)

 - NVIDIA features:
     DLSS works on GeForce RTX 20 series GPUs and later (not checked on the RTX 20 series).
     Ray tracing and Reflex work on GeForce RTX 30 / 40 / 50 series GPUs (laptop GPUs included).
     Frame Generation works on GeForce RTX 40 / 50 series GPUs (x3 only on the RTX 50 series).
     On AMD or Intel GPUs the game runs without these features.
     If the game is well received, I will add FSR support. (It takes a very long time to implement...)

------------------------------------------------------------
3. Installing and starting
------------------------------------------------------------
 1) Right-click the downloaded ZIP and open "Properties".
    Near the bottom of the "General" tab, tick "Unblock" and press "OK".
    (If there is no such line, you can skip this.)

 2) Extract the ZIP anywhere you like, for example your Desktop or Documents.

 3) In the extracted folder, open the "CORNPULSE V0.96" folder
    and double-click CORNPULSE.exe.

 4) If "Windows protected your PC" appears,
    press "More info" and then "Run anyway".
    This appears because the game is a free release from one person and has no code signature.

 * On Windows 11 PCs where "Smart App Control" is on, apps without a signature cannot start.
    The steps to turn it off are in section 1-2 of Troubleshooting.html, next to this Readme.
    Do not turn off "Smart App Control" on a company or school PC.

 * If your antivirus software detects or quarantines the game, stop and keep your protection on.
    Do not assume it is a false positive, and do not allow it or restore it from quarantine.
    How to check that your ZIP is the official file (SHA-256) is in section 1-3 of Troubleshooting.html.

------------------------------------------------------------
4. The first start
------------------------------------------------------------
 - The terms of use are shown. Choose "AGREE AND START" to begin.
   If you choose "DECLINE AND QUIT", the game closes.
   * The game uses paid assets, so it needed terms of use.

 - A screen asks for your first settings (mouse sensitivity, field of view, graphics quality).
   You can change all of them later in "OPTIONS / SETTINGS".

 - The graphics preset that fits your GPU is picked for you (up to ULTRA).
   NIGHTMARE is used only when you choose it yourself.

 - The UI size follows your screen resolution automatically
   (100 % at 1920x1080, 150 % at 2560x1440, 200 % at 3840x2160).

 - The game starts in fullscreen.
   Press T, or choose "TOGGLE FULLSCREEN" on the title screen, to switch to window mode.
   A UI size you adjust by hand is remembered separately for fullscreen and for the window.

------------------------------------------------------------
5. Controls and how to play
------------------------------------------------------------
 - See "MANUAL" for the controls and how to play.

 - You can change the key bindings in "OPTIONS / SETTINGS" -> "02 / KEY CONFIG".

------------------------------------------------------------
6. Graphics quality and performance
------------------------------------------------------------
 - There are five graphics presets:
     POTATO, LOW (Materials Only), HIGH, ULTRA and NIGHTMARE (Very Demanding)
     Troubleshooting.html lists PC setups and what to expect on them.

 - "ADVANCED" lets you fine-tune the graphics
   (shadows, outlines, destruction, rain, light shafts, portal resolution and more).
   Changing the graphics preset puts them back to their default values.

 - NIGHTMARE adds debris when buildings break (Destruction), so it is very heavy.
   Turning on ray tracing makes it heavier still.

 - The frame rate cap is 144 by default (60 for potato GPUs). You can change it in "OPTIONS / SETTINGS".

 - On a large screen (an ultrawide such as 3440x1440, or 4K), if the game is slow,
   lower "Render resolution" or use DLSS (GeForce RTX only).

------------------------------------------------------------
7. Where saves and settings are kept
------------------------------------------------------------
 - Settings, suspended games, logs and the record of your agreement to the terms are kept in
   the %APPDATA%\CORNPULSE folder.
   Type %APPDATA%\CORNPULSE into the address bar of File Explorer to open it.

 - Deleting this folder deletes your settings and saves too.

------------------------------------------------------------
8. Uninstalling
------------------------------------------------------------
 1) Move the game folder to the Recycle Bin.

 2) To delete your saves and settings too, also move the "%APPDATA%\CORNPULSE" folder to the Recycle Bin.

 3) Also move the "%LOCALAPPDATA%\CORNPULSE" folder to the Recycle Bin.
    It holds the shader cache that speeds up graphics setup.
    Type %LOCALAPPDATA%\CORNPULSE into the address bar of File Explorer to open it.

------------------------------------------------------------
9. Troubleshooting
------------------------------------------------------------
 - A detailed guide, Troubleshooting.html, is next to this Readme.
   Double-click it to open it in your browser (it opens without an internet connection).

 - The game does not start, or closes at once
     Update your GPU driver.
     Check that your GPU supports DirectX 12.

 - The game is slow or stutters
     Choose a lower preset, or turn off the heavy items in "ADVANCED" (the ones marked "(heavy)" or "(very heavy)").
     Turn ray tracing off.

 - The screen stops on the CORNPULSE logo
     A graphics problem has occurred and the game cannot continue.
     Close the game and start it again.

 - When you report a bug, it helps if you write:
     what you were doing when it happened
     your PC setup (CPU and GPU, GPU driver version and Windows version)

 - The log file is in %APPDATA%\CORNPULSE (native-startup.log).

------------------------------------------------------------
10. Streaming, videos and screenshots
------------------------------------------------------------
 - You are free to stream, record, upload videos and share screenshots.
   You may earn money from them (ads, memberships, tips and so on). You do not need to contact us.

 - You may not publish the music, voices or other assets on their own.

 - You may not make it look like an official stream or video of the developer.

 - Please don't trash-talk it too much, or I'll lose my motivation lol

------------------------------------------------------------
11. Terms of use and licenses
------------------------------------------------------------
 - The terms of use are shown the first time you start the game.
   You can read them again at any time from "TERMS OF USE" on the title screen.
   The Japanese version is the official one; the English version is a machine translation.

 - You may not sell or redistribute this game.
   When you introduce the game, please point people to the official download sites (GitHub and BOOTH).

 - The licenses of the software and assets are here:
   "LICENSE NOTICES" inside "TERMS OF USE", and inside the "CORNPULSE V0.96" folder

------------------------------------------------------------
12. Contact and bug reports
------------------------------------------------------------
 - Please send questions and bug reports as comments on the developer's YouTube channel.
   Please write them in the comments of a CORNPULSE video.
   Channel: https://www.youtube.com/channel/UCO9s2_k1KMrGFU9SdpybE3Q

 - Comments are public and can be seen by others.
   Please do not write personal information (real name, address, phone number, email address, passwords and so on).

------------------------------------------------------------
13. Health and safety
------------------------------------------------------------
 - The game has flashing lights, intense screen movement and violent scenes.
   If you have ever had a seizure caused by light, or you are unsure about your health,
   talk to a doctor before playing.

 - If you feel unwell, or your eyes or hands hurt, stop playing at once and take a rest.

 - The game can put a heavy load on your PC. Please play with suitable settings.

 - The game is so hard that it may cause you mental discomfort.

------------------------------------------------------------
14. About ReShade (no-reshade version)
------------------------------------------------------------
This ZIP does not include the part for ReShade (cornpulse_reshade.node).
ReShade cannot be used with this version.
If you want to use ReShade, please use the normal version, CORNPULSE_V0.96.zip.
Everything else in the game is the same as in the normal version.

------------------------------------------------------------
15. Credits
------------------------------------------------------------
Planning and production: Fields Food
Girl illustration: VULCAN
Some voices: Mystery Voice Actor Miura
BGM: Fields Food (AI-assisted)
3D models: Fields Food (AI-assisted), various assets
Sound effects: various assets
Textures: ChatGPT, assets
Lead programmer: Claude
Special thanks:
虚無お姉さん
サーモンサンド
らふりんぐるす
ツインテールの尻尾
紅長良
うーくん
リミマ
じゃすちぶせぶん
まるぜんらいす
たにし
寝子叉
ひやらぎ
がまぐち太郎
ElevenTI
毒茸ノ木
もやし眼鏡
でけえキノコ
御前お前
なおにゃん
シトノ
ゆーか
まるる
おにたま
豆大福
Nowa_yout
AxCiel
めがたんてぃぬす
ぽっぱぁ
田川まりん
ななし３
toho
muvaru
ぱんだ寿司
はるどら115
caitsith
ラファール
TC
ちーぷい
NQ2B
レアル
さきがけ
コウLAN
いのてる
もとこっぽら
ごっぱん
マイナット
みのむし
ディボボボww
8年前の卵
帰宅部
黒糖まんじゅう
Daudai
ブラウ
ちぇあ
暁ゲン
クスノキ
夏野菜
ミナータ
魚介スープ
梅酒くじら
katokiyu
トテップ
ツヴァイニャンダー
野良軍曹
脳天ワサビ
飲みやすい猛毒
クランク
虚無きのこ
ネオ
あるちざん
ゆずみけ
Vault3024
猫の奴隷
おりは
居眠りラー油
花より団子
ぱちめご
よざくら
あおひげ
れおらふ
凛
RemixChang
ミモリ
noname_i
藍空
あるる
m4ny
でんでん虫
ケレプノイェ
Axzin33
ねるね
ドドスコ・ドスコイ
つぶ餡派を狩る者
黄昏し茸
やらかし太郎
あれい
たくあん777
わらやー
バスター武田
司馬犬太郎
Maplesoda
ちょこね
hiroike
マナー講師如月
ジャッカル柴田
茶々太郎
ゆきちちゃん
さらだんご
飲むふりかけ
マーサ
ノクタリ
Agent S
イクマイク
エマティン
Touga9910
Gyantain
猫かん
御禊
ぱる
xAkuRonin
べるきょ
ちゅちゅめ
ストロングソロ
いろいろは
宝島少年
ちゃび
どこいくねん
アンニュイ犬
カリカントン
すみにゃろす
よよよ＝サン
Asaka
ξ988
まぶぶ
いわしの味噌汁
あさっしー
DEMEKING
たれぞう350GTR
Sinkaijin
とってもそでぇ
KITIPON
Ivylove
流浪騎士
うにまる
TsuruCola
井伊猫にゃん
フレンドリーファイア職人
Funter4129
bqgy@夕暮
ロング長井
ドラゴン
ぶる
もび
PMAN
Ker0313
ぱるだよぉ
すぺくちゃー
カピバラ二等兵
めぃもたそ
Hisui_Yui
鳳凰
kuno
boost_diva
ピハル
lain-3470
roloc
のぶおじ
宇佐見あまの
Ryuu0022
iicyan
弐式
野良妖精
L-_-cat
E05mush
とろーる
キナツ2037
cooz
Lightningwolf
ネコランド
cr4zyFox
Kiki
きたにんじん
鶯谷渡
oichandesuuuuu
スラナイ
闇のカレーライス
piyoniko
揉み消して冬将軍
ツイスターキャロル
もっつぁ
taiyaki
neroyo
Hey CH
バン五郎
ファビュラス斉藤
ちくわさん
ysok
Cochon
お肉三等兵
Krypt
けんけん
ごほうび唐揚げ
ryugen
Nozo178
のり弁マン
クエー
りんが
ぬぬふふぬ
パカ
You-ya.k
Jep
メガ巨大コンドル
iu
MadCurtain
ホワイトレイヴン
Mirabilis
すろーぷ
てん
小早川焼肉
mittuuu
こめばたけ
ゆっくりさん
frogneer
れふこ
Nama12
のーうぇー
Nosker
ゴリラノヴィッチ
Bakeddogg
末端消費者
Tontoro
鈴木xxx
manbe058
ani_the_kiss
オレはバスケス
oos1o
きのこ
オレンジ
えいび
Hr4w-583n
kury_meron
あるた
H4T0
harusaki
ホタカッター
関ケイス
DIA
たぬき
ぴっちー
くろーく
さみあ
スイ
Lapis
うすしおぽち
えびてんふらい
4ro9ma
きょうぞう
動く点P
イモクボ
たぬきごはん
efa23
まっちゃまん
柴五郎
ぬっさん
バミトラ
Nikoss
バンブー侍・T
torukia
Noark
TOY
イズァペン
みずゆ
何者只者
D56
STTT
DAKKII
敵影
はーげんと
テネガー
ほるるん
d3qth
鮭狂い
やっほーう
Ganda
えんけい
つくね
ひろきゅん
よぴよぴ
やるやん
sent
Flekak
Kazuki
楓月
のいぞー
テリヤキ
NaoqNao
ひす子
kikkokanatax
和尚イェニツェリ
RAIKAfps
ミウラ
ふぁんふぁん
寒鰤亜希
MASA
若宮花恋
タルタリィーヌ
ダスティ
Naisar
さきいか
薄紅色のジャベリン
Akagire
woopoa
みなっち
RinderDragon
常時 眠田
Cr4ZyCat
れあ
Tatara
傭兵chestnut
すらら
えるドッグ
Haulvatat
紅茶
おそらく犬
ブラン
自由な行商人ティア・ラ・シェル
野中庚巧
初見えいび
ウルスーフォ
おとん
harappa_rapper
まっちゃん
皇帝ハマチ３号
sorbet
garireo
チョーイーネナボリューション
あみぃ
モアタピ
0024
ナス竹輪
咲華にわか
鴨野郎
Itera O. Adapt
ねこなで突撃隊
mishin0530
ZeL'u
koroshiya1
悠蒼
ぴゑ～る
つなお
とよよん
かめさん
にょうばり
両親の仇
破裂南瓜
もた子1216
たー
ぴーちゃん
izuping
昼行灯
不労公務員　キサキ
Gorebrave0439
まも
xAku_Ronin
zyamu
7割敵
作家名チーズ
Kodaka
アブソリスティ
Eblan
warabeeeeeeeee
オムライ・スー
はかせやで
クロマメ
狩りする狼犬
まくろ
伸び切ったカレーうどん
bagaran
CokeRoach
すらまぐ
ろいん
まきまき
グレン・バローネ
ノディ
しわす
ciroru
Haro
スカポンタン
苺のたると
Hidarrin
komajiii
佐々木シュバルツ
きゃみむー
calarge
AMON
HINOKIBOU
nicochu
suama
まるっち
jinyou221119
きな粉カレー
からあげboy会長
ちぼつつみ
しめさばさん
神楽桜花
水が美味い
shEzU_422
甘党
ヴォーダイン1世
BEA_Yakin
S0U2_nz
おれんちベンチ
へちまパフェ
ワサビMASTER
フォロー上限を許すな
トマトとまとトマト
コーギーちくせつ人参
ゆうそっくす
農業長
かかおまめ
たべかけのイワシ
ねむねむ
esaka回廊
Jane・Dоe
柊ニコ
Happymc
bongu
embos
NO FACE
竹原スナイパーライフル
もやっさん
H3Y5
もちもち
だんぐえん
ちぇる。
ねむしん
fireCabbage027
のぞみん５
soratoki
ポテロイド
ジャックラン
ンウルダーク
てつせいか
おったまげ〜ミング
フォロン
ナゥミル・イェル
わーもん
電猫
狂夜
riely045
るのも
ちーに
DownYasuyuki
ごまお
食う寝る算段す
カサツ
In@mIChaNNeL
あだぼっち
haku
れーくんだお
原動機付きキツツキ
銀河の旅人
怠惰なノスケ
最弱
ノクターナル
JuicyOniku
だんてむ
しゅー
マグログミ
腐れ豆腐
ひこーき
就活浪人のTRGN
ハヤアユ
醤油返し
むらしん
tamedo_Rark
Saikuruman
緑一色単騎街
またぴね
Lamroa8432
inamisan
くもにら
じゅけ
ねこさん
REDRUM
kurymeron
karaage
Popposan
Comet318
ちけぺい
Ta18key
トントロ
toista
かーまいん
にちぇまる
ジュニア
二重の極みｱｧｧｧｧｧｧｧ
戦犯ザムライ
アツの宮
MYA Server
Y-O
Tete
ハワイアン平面モデル
Singin
Xenum機甲兵14
黒木御影
ライマー
Rukki
IXA0108
Future
でいすい
パキライス
影薄人間
もとやそ
まさかの佐々木
ブレイブ
番あら猫
ゆっくりたく
マンボウ太郎
きんちゃく-c5q
あどにす@zkr
nao876876
l2enk0n
suibots
ひき肉
チャンコ
tof0xo
オトモ
レッドサンダー
U5H1
らいむ
リトル般若
きいろいとり
bocho
Keriburi
morumamo
†カラアゲ†
fingle
深夜ラーメン神
埼玉打撃
jun_masu
無学三十六計
サンハウザー松崎
あるてぃめっとどらごん
センデン
PETTE
蟹一段活用
ふーんで
おさかな
ぱんどぼろー
獅子夜
syou
thzakku
蒼蓋
みおみおみおみお
カツラン
畑良家 新斗
にゃんとる
じ・あーす
haruto1718
罠平男
げるお
こけこけこけっこ
Gelatinizer
ラーメンカタメコイメ
フリップナイト
かかって恋
おこちゃ
SPIRAL
Unknow
旦那氏
パッセル
Takotyan25
RGB
sato_55555_sato
Cstrack
らぶしょ
ライラック
沖ボリべんた
骨
sinmau
ハル
Haru4
GEM3649
KjtCqt
hyde_vv
はがまで炊かれたご飯
HitmanStrange47
蛟_竜潜
おはし
ぽてんす
揚げ天ぷら
tinzamu
SAWARA
にゃにゃーと
iKaika東
テイキー
れいとみ
きじむ
人格入りロボット
カネの化身
スタタラー
むぎちゃダン
もこちむ
瞬間神エイマー
たゃちゃん
かろめ
ウラオモテヤマネコ
みそらんらん
Nemuchkin
Heiron
ぱわーK
満腹へるしぃ食堂
ひろくんw
テツクズ
ちと
塩鮭太郎
ぽんず
エスケー
Lime Frozen
Go聖子
Shimny
rnornizi
うろつき童子
乱雑な改変
きゃたぴら
hairanndo
おちむしゃ
豚の帽子
ふぃーねお嬢様
ひらめ
青嬾
SSK-0625
電気インド人
コンパイラ米
syaruko
鶏河 ねぎま
イシム
アル爺
只野我楽太
YuukiXYZ
へまや
タスク
れんれん
刺身
そるぺ75
結乃空

