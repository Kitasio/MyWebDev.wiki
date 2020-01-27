1. ### Go to bootstrap and copy the "Starter template" to your HTMl file, you might wanna download bootstrap and link to it locally, but they say for production better use CDN.
2. ### Create your style.css and put it under the bootstraps one, in css file make some default configurations, for example:
```
body{
	font-family: 'Monserrat', sans-serif;
	min-width: 320px;
}
img{
	max-width: 100%;
	height: auto;
}
section{
	padding: 100px 0;
}
h3{
	font-style: italic;
	font-size: 42px;
	font-family: 'Palatino Linotype'
}
h4{
	font-weight: 600;
	font-size: 44px;
}
```

3. ### At the end of your style file you can add configuration boxes that tell how to behave in different screen resolutions, here's example for medium screen:
```
/* ==============SCREEN=============== */

@media only screen and (max-width: 991px) {
	.navbar .nav-item {
		padding: 0 0;
		font-size: 14px;
	}
	header p {
		margin-top: 200px;
	}
}
```

4. ### Making a responsive navbar burger
```
@media only screen and (max-width:400px){
    .burger-nav {
        display:block;
        height:40px;
        width:100%;
        background:url(images/burger.png) no-repeat 98% center;
        background-color:#404040;
        cursor:pointer;
    }
}
```