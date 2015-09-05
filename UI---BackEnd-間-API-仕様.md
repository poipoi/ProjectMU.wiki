# UI <-> BackEnd 間 API 仕様
## シーケンス
![](http://www.plantuml.com/plantuml/img/bLBFIW916B_FKmoULEW59CGqXRth0qmxaotfRCpE9jvi1o6Li8ENK0HB2-eIH2Gbz33ZhleMpRYAYbww3D_ylh-_t_Ub78uOTyib0939RGOZ1OUm24GEr0OuirsA4Qigt0XH0vWsvSmkmKWQcPTPYfTuEWj0mO17IMN11BosBGmTmjshQ6mRpw6oLQhc6I5nM2HyyutgZ7MeUXDGUe_I6qhHaE9LYW_flGVjzgpp0_HWcoZHazwlyWVDoNJSsfi1CrJ9eFAw_7zIdGkRRwLkUOcMwZY7J0BZISqZWoYsCE94O_jK_Dh3_AathzKNWuvYu8ls8IhJx-6YVZVhZeD6Qt4p3fhzNUNCKBEConYXVDd9eXoUAyCutUaNLj82YfOK0oacqlkIuaLpNJNU1Cy-xuD-xz10-Oh5EM7BHRn9xrblGTpwzP7Vx1vQzYh-n3JLrV2emvb5Yn25tzXU1g5u9HL8ALiTuHy0)

```
@startuml

actor "User" as User
boundary "UI" as UI
control "BackEnd" as BE

UI -> BE : void setup()
UI -> BE : FamilyTree* getFamilyTree(void)
UI -> UI : アイドリング描画
User -> UI : ボタン押下
UI -> BE : void drawCam(void)
User -> UI : ボタン押下
UI -> BE : void shotCam(void)
UI -> BE : vector<Face *> getCandidateFace(void)
UI -> UI : 候補者顔画像描画
User -> UI : 交配相手選択
UI -> BE : Face* getCurrentFace(int faceID)
UI -> UI : 交配アニメーション描画
UI -> UI : 結果描画
User -> UI : Twitterアカウント入力
UI -> BE : void setTwitterAccount(string account)
UI -> BE : void end(void)

@endumla
```