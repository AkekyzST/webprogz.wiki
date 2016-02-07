<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Laboratory 4.1 - Changing content dynamically</title>
	
	<style type="text/css">
		body {
			text-align: center;
			font-family: Tahoma;
			padding: 0;
			background: #fff;
			font-size: 12px;
		}

		.clear {
			clear: both;
		}

		#wrapper {
			margin: 0 auto;
			width: 1000px;
		}

		.header {
			padding: 10px;
			border-bottom: 1px solid #ccc;
		}

		.rightHeader {
			float: right;
			text-align: right;
		}

		.logo {
			float: left;
			color: #0072bc;
			text-align: left;
		}

		.logo h1 {
			font-size: 22px;
			font-weight: bold;
			padding: 0;
		}

		.logo h2 {
			margin: 0;
			font-size: 12px;
			padding: 0;
		}

		.left {
			float: left;
			padding: 10px 5px;
			max-width: 200px;
			text-align: left;
		}

		.right {
			float: right;
			padding: 10px 0;
			width: 790px;
			text-align: left;
		}

		#headerForm {
			display: none;
		}
        
        #leftForm {
            display: none;
        }
        #rightForm {
            display: none;
        }
	</style>

	<script>

		var main = {
			show: function(){
				document.getElementById("wrapper").style.display = "block";
			},

			hide: function(){
				document.getElementById("wrapper").style.display = "none";
			},

			setTitle: function(title) {
				document.getElementById("header1").innerHTML = title;
			}  
		};
        
        var left = {
            show: function(){
				document.getElementById("wrapper").style.display = "block";
			},

			hide: function(){
				document.getElementById("wrapper").style.display = "none";
			},
            
            setTitle: function(left) {
                document.getElementById("leftContent").innerHTML = left;
            }
        };
        
        var right = {
            show: function() {
                document.getElementById("wrapper").style.display = "block";
            },
            
            hide: function() {
                document.getElementById("wrapper").style.display = "none";
            },
            
            setTitle: function(right) {
                document.getElementById("rightContent").innerHTML = right;
            }
        };
        
		var headerForm = {
			show: function(){
				document.getElementById("headerForm").style.display = "block";
			},
			hide: function(){
				document.getElementById("headerForm").style.display = "none";
			}
		};
        
        var leftForm = {
            show: function() {
                document.getElementById("leftForm").style.display = "block";
            },
            hide: function() {
                document.getElementById("leftForm").style.display = "none";
            }
        };
        
        var rightForm = {
            show: function() {
                document.getElementById("rightForm").style.display = "block";
            },
            hide: function() {
                document.getElementById("rightForm").style.display = "none";
            }
        };

		function onChangeHeader() {
			main.hide();
			headerForm.show();
		}

        function onChangeleft() {
            left.hide();
            leftForm.show();
        }
        
        function onChangeright() {
            right.hide();
            rightForm.show();
        }
        
		function saveMainHeader() {
			headerForm.hide();
			main.show();
			main.setTitle(document.getElementById("txtMainHeader").value);
		}
        
        function saveleft() {
            leftForm.hide();
            left.show();
            left.setTitle(document.getElementById("txtleft").value);
        }
        
        function saveright() {
            rightForm.hide();
            right.show();
            right.setTitle(document.getElementById("txtright").value);
        }
     
	</script>
</head>

<body>

	<!-- MAIN -->
	<div id="wrapper">

		<!-- HEADER -->
		<div id="header" class="header">

			<div class="logo">
				<h1 id="header1">Test dynamic content</h1>
				<h2 id="header2">JavaScript Laboratory</h2>
			</div>

			<div class="rightHeader">
				<button id="btnChangeHeader" onClick="onChangeHeader()">Change</button>
			</div>

			<div class="clear"></div>
		</div>
		<!-- END: HEADER -->
		
		<!-- LEFT -->
		<div class="left">
			<div id="leftContent">
				This is left content
			</div>
			<br>
			<button id="btnChageLeftContent" onClick="onChangeleft()">Change</button>
		</div>
		<!-- END: LEFT -->

		<!-- RIGHT -->
		<div class="right">
			<div id="rightContent">This is right content</div>
			<br />
			<button id="btnChangeRightContent" onclick="onChangeright()">Change</button>
		</div>
		<!-- END: RIGHT -->
	
		<div class="clear"></div>

	</div>
	<!-- END: MAIN -->

	<!-- HEADER FORM -->
	<div id="headerForm">
		<label for="txtMainHeader">Main header</label>
		<input type="text" name="txtMainHeader" id="txtMainHeader" />
		<button id="btnSaveMainHeader" onClick="saveMainHeader()">Save</button>
	</div>
	<!-- HEADER FORM -->
    
    <!-- LEFT FORM -->
    <div id="leftForm">
		<label for="txtleft">Left Content</label>
		<input type="text" name="txtleft" id="txtleft" />
		<button id="btnSaveleft" onClick="saveleft()">Save</button>
	</div>
    <!-- LEFT FORM -->
    <!-- RIGHT FORM -->
    <div id="rightForm">
        <label for="txtright">Right Content</label>
        <input type="text" name="txtright" id="txtright" />
        <button id="btnSaveright" onclick="saveright()">Save</button>
     </div>
    <!-- RIGHT FORM -->
</body>

</html>
****