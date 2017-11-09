# このシミュレータの前提条件
100 story point(sp)のプロダクトを完成させるためには以下の条件が成り立つと仮定する  

## Waterfall
1. 人間は(1ヶ月に?)、17という規模の設計(Design)を完成できる
1. 人間は(1ヶ月に?)、10という規模の製造(Implementation)を完成できる
1. 人間は(1ヶ月に?)、11という規模のテスト(Test)を完成できる

### WIP: ロジック
1~3を満たすためのロジック  
1. 100spの設計を完成させるには 100design 必要である
    * 100design 完成させるには(1ヶ月に?) `17`という規模の設計力が必要  
1. 100spの製造を完成させるには 100imprementation 必要である
    * 100imprementation 完成させるには(1ヶ月に?)`10`という規模の製造力が必要  
1. 100spのテストを完成させるには 100test 必要である
    * 100test 完成させるには(1ヶ月に?)`11`という規模のテスト力が必要  

![calculation logic](https://raw.githubusercontent.com/wiki/swdev-29P31/watermelon/images/Day6/Standard.jpg)

### Example
* ToDo

## Scrum
1. (6人のチームは?)12 Story Point/Sprint(Velocity: 12)完成できる  
*ToDo: 人数について話してない・・?6人と置いてしまっていい気がする*  

### ロジック
2を満たすためのロジック  
1. Sprint期間は0.5ヶ月  
→ 9 Sprintで完成する場合は4.5ヶ月で完成する  
* この時、以下のような値を導くことができる
    * 何ヶ月で100spを完成させることができるかを知りたい場合
        * input: Sprint期間
        * output: 100spを完成させるまでの期間(何ヶ月かかるか)
    * 必要なVelocityを知りたい場合
        * input: 100spを完成させるまでの期間(何ヶ月で完成させる必要があるか)
        * output: 100spを完成させるまでのVelocity

### Example
* Total: 100
* Sprint Period: 0.5 (month)
* Velocity: 12

以上のような場合、  
　=> 100sp完成までに9sprint(4.5ヶ月)必要


