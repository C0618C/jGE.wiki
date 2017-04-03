



## ShowObj及可视化部件使用示例
```JavaScript
    let _jGE = new jGE();
    let vp = document.getElementById("view_port");
    vp.appendChild(_jGE.GetDom());//将Canvas加入到Dom

    let obj1 = new ShowObj({ x: 180, y: 200 });
    //加入多边形部件
    let b_l = 10;
    obj1.add(new $tk_path({
        styleType: 'stroke', style: `white 1`, points: [
            [-4 * b_l, 2 * b_l], [-2 * b_l, 4 * b_l], [2 * b_l, 4 * b_l], [4 * b_l, 2 * b_l], [4 * b_l, -2 * b_l], [2 * b_l, -4 * b_l], [-2 * b_l, -4 * b_l], [-4 * b_l, -2 * b_l], -1
        ]
    }));
    //可选加入其它部件
    //...
    _jGE.add(obj1);//加入到场景

```