In google task - I have added the notificaion icon and my image and recently view
Output is-
![](https://github.com/jyotimunde/Web-Cloud-Mobile-Programming-/blob/master/ICP1/Documentation/google%20Task/google%20task.PNG)

Code-
`<DOCTYPE html>
    <html>
    <head>
        <link href="style.css" type="text/css" rel="stylesheet">

    </head>

    <body>
    <ul id="nav-bar">
        <li><a href="#" class="nav-bar-opacity">Gmail</a></li>
        <li><a href="#" class="nav-bar-opacity">Images</a></li>
        <li><a href="#"><div id="menu-icon" class="nav-bar-opacity"></div></a></li>
        <li><a href="https://www.freeiconspng.com/img/16614" ><img src= "C:/Users/jyoti/Desktop/bell.png" alt="bell icon" style="height: 30px; width: 30px; border-radius: 40%" ></a></li>
        <li><img src= "C:/Users/jyoti/Downloads/me.jpg" style="height: 50px; width: 50px; border-radius: 50%"></a></li>
    </ul>

    <div class="main-content">
        <div id="logo">
            <img src="https://www.google.com/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png" alt="Google logo">
        </div>
        <div id="search-bar">
            <input type="text" name="search">
            <a href="#" id="speech-link"><img src="https://lh5.googleusercontent.com/OorCLDb2xlVQ4P2MDNCiwAnpv0K1ZrcDwEwRS3sOfDMrnYTnVPvCh7WtFQMbZ_S9u_jzcSLd8g=s128-h128-e365" alt="Speech icon"></a>

        </div>
        <div class="buttons">
            <button name="Google-Search"><p>Google Search</p></button>
            <button name="Feeling-Lucky"><p>I'm Feeling Lucky</p></button>
        </div>
        <div class="row">
            <div class="column">
                <img src="https://cdn.geekwire.com/wp-content/uploads/2014/09/amazon-new-look-620x444.jpg" alt="1recentview"
                     style="float:left; width:30%;padding: 5px; display:table;">
            </div>
            <div class="column">

                <img src="https://venturebeat.com/wp-content/uploads/2014/06/netflix-site-redesign.jpg?resize=1024%2C527&strip=all" alt="2recentview"
                     style="float:right; width:30%;padding: 5px;display:table">

            </div>
            <div class="row">

                <img src="https://i.ytimg.com/vi/1Ye13rAOhCI/maxresdefault.jpg" alt="3recentview"
                     style="float:left; width:30%;padding: 5px;display:table">
            </div>
            <div class="column">

                <img src="https://i.pinimg.com/originals/54/52/98/5452988b6bcf07206d7f9ff618f41dc3.png" alt="4recentview"
                     style="float:right; width:30%;padding: 5px;display:table">
            </div>
            <div class="column">
                <div class="row">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTvGdFkb7ONiFyXVyFfKNJaDvgoBwpXRckjcB2P422L19ja40JG" alt="5recentview"
                         style="float:right; width:30%;padding: 5px; display:table;">
                </div>

                <div class="row">
                    <div class="column">
                        <img src="https://lh3.googleusercontent.com/4LvOYyjnkFXg1OMSb76fC5MgzxbDZiBCiQvvuy9k3wYpd_CPTcFHmFd3Wujhwp29ULd-Jw1W4Q=w640-h400-e365" alt="6recentview"
                             style="float:left; width:30%;padding: 5px; display:table;">
                    </div>
        </div>
            </div>
        </div>
    </div>
    </body>
    <footer>
        <div class="bottom-nav">
            <ul class="ul-left">
                <li><a href="#">Advertising</a></li>
                <li><a href="#">Business</a></li>
                <li><a href="#">About</a></li>
            </ul>
            <ul class="ul-right">
                <li><a href="#">Privacy</a></li>
                <li><a href="#">Terms</a></li>
                <li><a href="#">Settings</a></li>

            </ul>
        </div>
    </footer>
    </html>
</DOCTYPE>`

Css-
`* {
  margin: 0;
  border: 0;
  padding: 0;
  list-style-type: none;
}

body {
  font-family: Arial, sans-serif;
}

#nav-bar {
  height: 150px;
  margin-top: 20px;
  margin-right: 30px;
  position: absolute;
  right: 10px;
}
#nav-bar li {
  display: inline-block;
  padding: 5px;
  vertical-align: middle;
}
#nav-bar a {
  text-decoration: none;
  color: black;
}

#nav-bar a:hover {
  opacity: 1;
  text-decoration: underline;
}

.nav-bar-opacity {
  opacity: 0.7;
}

#menu-icon {
  background-image: url("https://ssl.gstatic.com/gb/images/i2_2ec824b0.png");
  width: 30px;
  height: 30px;
  background-position: -132px -38px;
  background-size: 528px 68px;
}

#menu-icon:hover {
  opacity: 1;
}

#sign-in {
  padding: 8px 11px;
  background-color: #4285f4;
  border-radius: 2px;
}

#sign-in-text {
  color: white !important;
  font-weight: bold;
  text-decoration: none !important;
}

.main-content {
  position: relative;
  width: 450px;
  height: 250px;
  margin: 0 auto;
  top: 25vh;
  display: flex;
  justify-content: center;
  align-content: center;
  flex-wrap: wrap;
}

.main-content img {
  width: 272px;
  height: 92px;
}

#search-bar {
  position: relative;
  flex-basis: 100%;
  height: 40px;
  margin-top: 20px;
  border-radius: 1px;
  border: solid 1px #DDD;
  box-shadow: 0px 2px 3px rgba(0, 0, 0, 0.16);
}

#search-bar:hover {
  box-shadow: 0px 2px 4px rgba(0, 0, 0, 0.25);
}

input {
  position: relative;
  width: 400px;
  height: 100%;
  left: 10px;
  font-size: 20px;
}

input:focus {
  outline-style: none;
}

#speech-link img {
  position: absolute;
  display: block;
  width: 32px;
  height: auto;
  z-index: 1;
  bottom: 4px;
  left: 388px;
}

.buttons {
  width: 25vw;
  display: flex;
  justify-content: center;
  align-items: center;
}

.buttons button {
  width: 160px;
  height: 45px;
  background-color: rgb(240, 240, 240);
  margin: 20px 5px;
  font-weight: bold;
  font-size: 15px;
  border-radius: 3px;
}
p {
  opacity: 0.5;
}
.buttons button:hover p {
  opacity: 1;
}
.buttons button:hover {
  border: solid 1px #BBB;
}
footer {
  position: absolute;
  width: 100vw;
  bottom: 0;
}
.bottom-nav {
  display: flex;
  height: 40px;
  justify-content: space-around;
  align-items: center;
  background-color: #EEE;
  opacity: 0.5;
  border-top: solid 1px #CCC;
}
footer li {
  display: inline;
  margin: 0 20px;
  font-size: 14px;
}
footer a {
  text-decoration: none;
  color: black;
}
.ul-left {
  position: absolute;
  left: 0;
  top: 10px;
}
.ul-right {
  position: absolute;
  right: 0;
  top: 10px;
}
footer a:hover {
  text-decoration: underline;
}`