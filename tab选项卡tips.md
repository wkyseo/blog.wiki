## tab选项卡CSS样式技巧 ##
li与div之间的留白，可以利用li:hover的border-bottom：1px solid #FFFFFF,**设置底边框颜色成白的，**

     #ul1{border-bottom: 2px solid #8B4513
     #ul1 li.active{border-top:2px solid #8B4513;border-bottom:2px solid #FFFFFF;}

## jquery代码 ##
        $(document).ready(function () {
            var $lis = $("#ul1 li")
            $lis.mouseover(function(){
                $(this).addClass("active")
                        .siblings().removeClass("active");
                var index = $lis.index(this);
                $("#tab-list>div").hide()
                        .eq(index).show();
            })
        })