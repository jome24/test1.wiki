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
1.定义引用变量
read table lt_data assigning <fs_data> index 2.
data(lr_data = ref #(<fs_data>).
lr_data->text1 = 'xxxx'.


