1.ABAP utilties-abap Editor 设置大小写
2.缩进 “格式优化”（Pretty Printer）
3.表达式vs关键字
"实例化对象
 DATA(e_receiver) = NEW event_receiver( )."推荐的写法
 DATA e_receiver TYPE REF TO event_receiver. "不推荐的写法
 CREATE OBJECT e_receiver.
 *调用方法（可以看到，传统的写法居然要5行...）
val = object->method( parameter = a ) "建议的写法
CALL METHOD object->method  "不建议的写法
    EXPORTING
       parameter = a
    RECIEVING
       return    = val.
*访问内表
SELECT * INTO TABLE @DATA(itab) FROM sflight
  UP TO 10 ROWS ORDER BY carrid.
TRY.
  DATA(ls) = itab[ 2 ].   "推荐的写法
  CATCH cx_sy_itab_line_not_found.
ENDTRY.
DATA ls TYPE sflight.
READ itab INTO ls INDEX 2.  "不推荐的写法
IF sy-subrc <> 0.
ENDIF.

4.命名规则
前缀
LT_ = Local internal table
LS_ = Local structure(work area)
LR_ = Local reference
GT_ = Global internal table
GS_ = Global structure(work_area)
GR_ = Global reference
 
5.单行长度： 72个字符

6.不定义带表头的内表with header line ：减少混淆

7..主程序表头注释 ：
开发人员、开发日期、标题、描述、版本、

8.包含及子程序命名规则 include
Events（TOP－OF－PAGE 等）   ：   zxxxE01
Subroutines(Form routines)  :    zxxxF01
PAI Modules                 :    zxxxI01
Global Data                 :    zxxxTop
input Help                  :    zxxxH01
  

9.变量命名规则

Type Name:T_

Internal tables (global): gt_

Internal Tables (Local):it_

工作区(structure): wa_

全局变量: g_

局部变量: l_

Ranges = r_

Selection screen parameter: p_

select-options : s_

函数参数命名规则：

IMPORTING parameters IM_<parameter name>

EXPORTING parameters EX_<parameter name>

CHANGING parameters CH_<parameter name>

返回参数 RE_<result>

变量定义顺序

 10.屏幕编号规则

选择屏幕编号范围：1000-1999

录入屏幕编号范围：1－999

子屏幕编号范围：3000－4999

注释规则

任何全局变量要简单解释作用或使用地方

任何函数超过30 行的函数或form 必须在关键位置加注释，解释操作意图

消息提示使用规则

消息请使用ZDEV 的标准的消息文本；

如果标准消息文本中没有的请找管理员增加，自己不得维护；

注释里的创建日期和修改日期必须认真填写为实际日期

Status 命名规则为:Menu+屏幕号,共用的为Menu+Main
 


