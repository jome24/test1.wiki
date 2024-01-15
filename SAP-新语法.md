data:
1.data()动态声明变量
优点：方便  缺点：只能声明字符型和整形，长度会参照数据长度

2.select动态声明内表、结构 
例子： select matnr,maktx from makt into table @data(lt_dat).
优点：方便  缺点：字段定义与select list 一致

3.Loop 动态声明结构
例子：Loop at gt_data into data(lw_data).  代码块    endloop.
优点：可以避免使用带表头的内表   缺点：上同

4.调用方法的时候使用动态声明变量
go_splitter_row->get_container(exporting row = 1 column = 1 receving container = data(go_cont)).
优点：避免因类型不一致而导致的dump

field-symbol：与DATA关键字类似，FIELD-SYMBOL允许在语句内部动态声明字段符号
2.1.动态声明字段符号：

" 在 LOOP 时动态声明字段符号，需要区分的是，普通定义使用的是 FIELD-SYMBOLS
LOOP AT gt_data ASSIGNING FIELD-SYMBOL(<fs_data>).
  ...
ENDLOOP. 
" 在 ASSIGN 时动态声明字段符号并分配
ASSIGN (lv_fieldname) TO FIELD-SYMBOL(<fs_field>). 

NEW 
1.NEW创建（实例化）引用对象
优点：可以替代 create object
 DATA lo_container1 TYPE REF TO cl_gui_docking_container.
  lo_container1 = NEW #( repid     = sy-repid      " 当前程序名
                         dynnr     = sy-dynnr      " 当前屏幕号
                         extension = 2000          " 当前长宽 )
                       ).
  " 若未提前声明类型
  DATA(lo_container2) = NEW cl_gui_docking_container( repid     = sy-repid      " 当前程序名
                                                      dynnr     = sy-dynnr      " 当前屏幕号
                                                      extension = 2000          " 当前长宽 )
            
ref
1.定义引用变量  " REF 的引用类似于C语言的指针p，指向对象的地址，操作对象地址的变量使用p->进行操作
read table lt_data assigning <fs_data> index 2.
data(lr_data)= ref #(<fs_data>).    "
lr_data->text1 = 'xxxx'.

value
1.VALUE作为赋值语句
主要用来为内表、结构、变量等对象赋值
…value dtype/#() 构造一个任意类型的初始值
…value dtype/#( comp1 = a1 comp2 = a2 …) 构造一个任意类型的结构体的初始值
…value dtype/#( ( …) (…) … )… 构造一个任意类型的内表的初始值
dtype# 意思是可以指定一个dtype的类型或者直接用#，用#时，其类型和被赋值的对象的数据类型一样。
例子：
 * VALUE dtype 方法赋结构，不需提前声明类型
  DATA(ls_data) = VALUE ty_data( matnr = '1024'
                                 mtart = 'FOOD'
                                 matkl = '10'
                                 text1 = '巧克力' ).
* VALUE # 方法赋结构，需提前声明类型
  DATA ls_data1 TYPE ty_data.
  ls_data1 = VALUE #( matnr = '1024'
                      mtart = 'FOOD'
                      matkl = '10'
                      text1 = '桌子' ).
 value特殊用法：
 " 赋值结构，并append到内表，该操作不会覆盖内表原有数据
  APPEND VALUE #( matnr = '1024' mtart = 'FOOD' matkl = '10' text1 = '桌子' ) TO lt_data.

  " 赋值结构，根据结构更新内表
  MODIFY lt_data FROM VALUE #( matnr = '1024' mtart = 'OFFICE' ) TRANSPORTING mtart WHERE matnr = '1024'.
 
注：在使用 VALUE 作为赋值语句时，默认会覆盖原有的数据，所以内表和结构使用value重新赋值时，原有的数据会被清空，可以通过BASE子句基于原有数据进行赋值

base
1 BASE 基于原有数据赋值
 ls_data = VALUE #( BASE ls_data
                     matkl = '20'
                     text1 = '蛋糕'
                      ).

for
1.FOR批量引入内表数据
lt_for = VALUE #( FOR ls_data IN lt_data                    " 循环lt_data 并将行项目赋值给ls_data
                    INDEX INTO lv_index                       " 行计数器
                    WHERE ( mtart = 'FOOD' AND matkl = '9' )  " 赋值条件
                          ( matnr = ls_data-matnr             " 赋值lt_for数据
                            mtart = ls_data-mtart
                            matkl = lv_index
                            text1 = ls_data-text1 ) ).
特殊不兼容：corresponding
*新方法
DATA(gt_for) = VALUE tt_data_new( FOR lw_data IN gt_data
                                  WHERE ( mtart = 'WATR' )
                                  ( CORRESPONDING #( lw_data ) ) ).
 
let
1 引入短生命周期变量
作用：可以用来简化部分冗余代码
*LET 语句中定义的临时变量同样只能在当前语句中使用，在其他语句中使用时会检查出语法错误
 " LET 感觉挺鸡肋的，在VALUE，SWITCH，COND等语句中用的时候可以声明临时变量使用
 DATA(ls_data) = VALUE ty_data(
                                 LET
                                   lv_matnr = '10203'
                                   lv_text1 = '今天是' && sy-datum
                                 IN
                                   matnr   = lv_matnr
                                   text1   = lv_text1
                               ).

 cl_demo_output=>display( ls_data ).

conv
1 数据类型转换
DATA(lv_int)     = CONV i( lv_str ).
DATA(lv_float)   = CONV float( lv_str ).
DATA(lv_matnr)   = CONV matnr( '100001' ).
CONV thead-tdname( '4500000013' )        " 文本名的值

SWITCH
1.动态赋值语句
  " 没啥好讲的，比较简单
  DATA(lv_index) = 2.
  DATA(lv_day)   = SWITCH char10( lv_index
                                  WHEN 1 THEN '周一'
                                  WHEN 2 THEN '周二'
                                  WHEN 3 THEN '周三'
                                  WHEN 4 THEN '周四'
                                  WHEN 5 THEN '周五'
                                  WHEN 6 THEN '周六'
                                  WHEN 7 THEN '周日' 
                                  ELSE        '没有这一天' ).
  WRITE lv_day.

cond 
1 类似case
  DATA(lv_num) = 3.
  DATA(lv_str) = COND string( WHEN lv_num = 0        THEN '这是特殊的偶数'
                              WHEN lv_num MOD 2 = 0  THEN '这是偶数'
                              WHEN lv_num MOD 2 <> 0 THEN '这是奇数'
                              ELSE '如果走到这儿，那真是见鬼了' ).
  WRITE lv_str.

CORRESPONDING
该语句在保持同名组件自动进行数据传递的基础上，MAPPING 可以允许我们将不同名称的组件映射到一起，EXCEPT 可以规避掉我们不需要传值的一些字段
 ls_data  = CORRESPONDING #( ls_zdata          " 基于ls_zdata对ls_data赋值
                              MAPPING
                                matnr = zmatnr  " 物料号映射
                              EXCEPT
                                text1 ).        " 排除文本描述

 REDUCE
1 循环处理数据
" 使用 REDUCE 来统计内表中特定条件的记录条数，或是汇总/拼接内表的部分字段
  ls_count = REDUCE #( INIT lw_count = VALUE ty_count( )
                       FOR lw_mara IN lt_mara WHERE ( mtart = 'Z001' )
                       NEXT lw_count = VALUE #( BASE lw_count
                                                  count = lw_count-count + 1 ) ).
  WRITE / ls_count-count.




