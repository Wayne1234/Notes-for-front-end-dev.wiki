关于垂直居中的几种方法，原链接：[Absolute Centering](http://codepen.io/shshaw/full/gEiDt)
对原文中的方法做了整合，重新写了HTML和CSS文件，目录结构如下：
```
css/style.css
index.html
```

index.html：
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="css/styles.css">
    <link rel="stylesheet" href="css/my-style.css">
    <title>CSS Alignment</title>
</head>
<body>
<div class="Center-Container" id="Main-Title">
    <h1 class="Title Center-Block Absolute-Center is-Variable">
        Absolute Center in CSS
    </h1>
</div>

<div class="Center-Block Absolute-Center is-Fixed is-Variable Modal" id="Fixed-Modal" style="width: 300px; height: 200px;">
    <div class="Center-Content">
        <h1 class="Title">Absolute Center,Fixed</h1>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container">
    <div class="Center-Block Absolute-Center is-Right">
        <h2 class="Title">Vertical Center,<br> Align Right.</h2>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container">
    <div class="Center-Block Absolute-Center is-Responsive">
        <h2 class="Title">Absolute Center,<br>Percentage Based.</h2>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container">
    <div class="Center-Block Absolute-Center is-Overflow">
        <h4 class="Title">Absolute Center,<br> With Overflow.</h4>

        <p>This box is absolutely centered within its container, with content set to overflow.</p>

        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent bibendum, lorem vel tincidunt imperdiet, nibh elit laoreet felis, a bibendum nisl tortor non orci. Donec pretium fermentum felis, quis aliquet est rutrum ut. Integer quis massa ut lacus viverra pharetra in eu lacus. Aliquam tempus odio adipiscing diam pellentesque rhoncus.</p>

        <p>Curabitur a bibendum est. Mauris vehicula cursus risus id luctus. Curabitur accumsan venenatis nibh, non egestas ipsum vulputate ac. Vivamus consectetur dolor sit amet enim aliquet eu scelerisque ipsum hendrerit. Donec lobortis suscipit vestibulum. </p>

        <p>Nullam luctus pellentesque risus in ullamcorper. Nam neque nunc, mattis vitae ornare ut, feugiat a erat. Ut tempus iaculis augue vel pellentesque.</p>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container">
    <img src="http://placekitten.com/g/500/200" class="Center-Block Absolute-Center is-Image" alt="Center Cat">
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container">
    <div class="Center-Block Absolute-Center is-Variable">
        <h4 class="Title">Absolute Center,<br> Variable Height.</h4>

        <p>This box is absolutely centered vertically within its container, regardless of content height.</p>

    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container Clear">
    <div class="Center-Block is-Negative">
        <h4 class="Title">Absolute Center,<br> Negative Margins.</h4>
        <p>This box is absolutely centered vertically within its container using negative margins.</p>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container Clear">
    <div class="Center-Block is-Translated">
        <h4 class="Title">Absolute Center,<br> Translate(-50%,-50%).</h4>
        <p>This box is absolutely centered vertically within its container using <code>translate(-50%,-50%)</code>.</p>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container is-Table Clear">
    <div class="Table-Cell">
        <div class="Center-Block">
            <h4 class="Title">Absolute Center,<br> Table/Table-Cell.</h4>
            <p>This box is absolutely centered vertically within its <code>display: table-cell</code> parent, which is within a <code>display: table</code> container.</p>
        </div>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container is-Inline Clear">
    <div class="Center-Block">
        <h4 class="Title">Absolute Center,<br> Inline-Block.</h4>
        <p>This box is absolutely centered vertically using <code>display: inline-block</code>, <code>vertical-align: middle</code> and a psuedo element.</p>
    </div>
</div>

<div style="height: 10px;color: #FFFFFF;"></div>

<div class="Center-Container is-Flexbox Clear">
    <div class="Center-Block">
        <h4 class="Title">Absolute Center,<br> Flexbox.</h4>
        <p>This Flexbox box is absolutely centered vertically within its container.</p>
    </div>
</div>
</body>
</html>
```

style.css:
```
body{
    font-family: Arial, serif;
}

#Main-Title .Title {
    font-size: 2.5em;
    width: 80%;
    text-align: center;
}

.Center-Block {
    background: #4fa46b;
    color: #FFF;
    padding: 20px;
}

.Absolute-Center {
    height: 50%;
    width: 50%;
    overflow: auto;
    margin: auto;
    position: absolute;
    top: 0;
    left: 0;
    bottom: 0;
    right: 0;
}

.Center-Container {
    background: #2e5f3e;
    color: #4fa46b;
    width: 100%;
    height: 400px;
    margin: 0 auto;
    clear: both;
}

.Center-Container {
    position: relative;
}

.Absolute-Center.is-Fixed {
    position: fixed;
    z-index: 999;
}

.Modal {
    border: solid 10px #2e5f3e;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.25);
}

.Absolute-Center.is-Right {
    left: auto;
    right: 0px;
    text-align: right;
}

.Absolute-Center.is-Responsive {
    width: 60%;
    height: 60%;
    min-width: 200px;
    max-width: 400px;
    padding: 20px;
}

.Absolute-Center.is-Overflow {
    height: 250px;
    max-height: 100%;
    overflow: auto;
}

.Absolute-Center.is-Image {
    width: 50%;
    height: auto;
    padding: 0;
}

.Center-Block.is-Negative {
    width: 300px;
    height: 200px;
    padding: 20px;
    position: absolute;
    top: 50%;
    left: 50%;
    margin-left: -170px;
    margin-top: -120px;
}

.is-Translated {
    width: 50%;
    margin: auto;
    position: absolute;
    top: 50%;
    left: 50%;
    -webkit-transform: translate(-50%, -50%);
    transform: translate(-50%, -50%);
}

.Center-Container.is-Table {
    display: table;
}
.Clear {
    clear: both;
}

.is-Table .Table-Cell {
    display: table-cell;
    vertical-align: middle;
}

.Technique .Center-Block {
    background: #619271;
}
.is-Table .Center-Block {
    width: 50%;
    margin: 0 auto;
}

.Center-Container.is-Inline {
    text-align: center;
    overflow: auto;
}

.is-Inline .Center-Block {
    text-align: left;
    max-width: 80%;
    /* max-width: calc(100% - 0.25em) /* Only for IE9+; */
}
.Center-Container.is-Inline:after, .is-Inline .Center-Block {
    display: inline-block;
    vertical-align: baseline;
}

.Center-Container.is-Flexbox {
    display: -webkit-box;
    display: -moz-box;
    display: -ms-flexbox;
    display: -webkit-flex;
    display: flex;
    -webkit-box-align: center;
    -moz-box-align: center;
    -ms-flex-align: center;
    -webkit-align-items: center;
    align-items: center;
    -webkit-box-pack: center;
    -moz-box-pack: center;
    -ms-flex-pack: center;
    -webkit-justify-content: center;
    justify-content: center;
}


```
