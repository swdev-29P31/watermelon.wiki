# WIP: このシミュレータの前提条件
100 story point(sp)のプロダクトを完成させるためには以下の条件が成り立つと仮定する  

## Waterfall
1. 人間は1ヶ月に、17という規模の設計(Design)を完成できる
1. 人間は1ヶ月に、10という規模の製造(Implementation)を完成できる
1. 人間は1ヶ月に、11という規模のテスト(Test)を完成できる

### WIP: ロジック
1~3を満たすためのロジック  

* 100sp

### Example
* ToDo

## Scrum
1. *6人のチームは* 12 Story Point/Sprint(Velocity: 12)完成できる  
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
        * output: Sprint期間

### Example
* Total: 100
* Sprint Period: 0.5 (month)
* Velocity: 12

以上のような場合、  
　=> 100sp完成までに9sprint(4.5ヶ月)必要


