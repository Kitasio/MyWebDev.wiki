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
https://www.w3schools.com/howto/howto_js_topnav_responsive.asp

5. ### Grid
```
<!DOCTYPE html>
<html>
<head>
	<title>Using CSS Grid</title>
	<style>
		body{
			color: #fff;
			font-family: 'Nunito Semibold';
			text-align: center;
		}
        #content{
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            grid-auto-rows: minmax(100px, auto);
            grid-gap: 10px;
            max-width: 960px;
            margin: 0 auto;
            grid-template-areas:
                "header header header header"
                "footer footer footer footer"
                "main main main main"
                "main main main main"
                "aside aside nav nav"
                "section section section section"
                "section section section section";
        }
        /* desktop grid */
        @media screen and (min-width: 760px){
    		#content{
    			display: grid;
    			grid-template-columns: repeat(4, 1fr);
    			grid-auto-rows: minmax(100px, auto);
    			grid-gap: 10px;
    			max-width: 960px;
    			margin: 0 auto;
                grid-template-areas:
                    "header header header header"
                    "aside main main main"
                    "nav main main main"
                    "section section section section"
                    "section section section section"
                    "footer footer footer footer";
    		}
        }
		#content > *{
			background: #3bbced;
			padding: 30px;
		}
        header{
            grid-area: header;
        }
        main{
            grid-area: main;
        }
        aside{
            grid-area: aside;
        }
        nav{
            grid-area: nav;
        }
        section{
            grid-area: section;
        }
        footer{
            grid-area: footer;
            background: #333 !important;
        }
	</style>
</head>
<body>

	<div id="content">

		<header>Header</header>
        <main>Main</main>
        <section>Section</section>
        <aside>Aside</aside>
        <nav>Nav</nav>
        <footer>Footer</footer>

	</div>

</body>
</html>
```