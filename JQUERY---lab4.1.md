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

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.0/jquery.min.js"></script>
	<script>
        
        $(document).ready(function() {
            $("#btnChangeHeader").click(function() {
                $("#wrapper").hide(function() {
                    $("#headerForm").show();  
                });
            });
        });
            
        $(document).ready(function() {
            $("#btnSaveMainHeader").click(function() {
                $("#headerForm").hide(function() {
                    $("#wrapper").show();
                });
            });
        });
        
        $(document).ready(function() {
            $("#txtMainHeader").keyup(function() {
                var value = $(this).val();
            $("#header1").text(value); 
            });
        });
        
        
        $(document).ready(function() {
            $("#btnChageLeftContent").click(function() {
                $("#wrapper").hide(function() {
                    $("#leftForm").show();  
                });
            });
        });
            
        $(document).ready(function() {    
            $("#txtleft").keyup(function() {
                var content1 = $(this).val();
            $("#leftContent").text(content1); 
            });
        });
        
            
        $(document).ready(function() {
            $("#btnSaveleft").click(function() {
                $("#leftForm").hide(function() {
                    $("#wrapper").show();
                });
            });
        });
           
         $(document).ready(function() {
            $("#btnChangeRightContent").click(function() {
                $("#wrapper").hide(function() {
                    $("#rightForm").show();  
                });
            });
        });
            
        $(document).ready(function() {    
            $("#txtright").keyup(function() {
                var content2 = $(this).val();
            $("#rightContent").text(content2); 
            });
        });
        
            
        $(document).ready(function() {
            $("#btnSaveright").click(function() {
                $("#rightForm").hide(function() {
                    $("#wrapper").show();
                });
            });
        });
               
                          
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
				<button id="btnChangeHeader">Change</button>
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
			<button id="btnChageLeftContent">Change</button>
		</div>
		<!-- END: LEFT -->

		<!-- RIGHT -->
		<div class="right">
			<div id="rightContent">This is right content</div>
			<br />
			<button id="btnChangeRightContent">Change</button>
		</div>
		<!-- END: RIGHT -->
	
		<div class="clear"></div>

	</div>
	<!-- END: MAIN -->

	<!-- HEADER FORM -->
	<div id="headerForm">
		<label for="txtMainHeader">Main header</label>
		<input type="text" name="txtMainHeader" id="txtMainHeader" />
		<button id="btnSaveMainHeader">Save</button>
	</div>
	<!-- HEADER FORM -->
    
    <!-- LEFT FORM -->
    <div id="leftForm">
		<label for="txtleft">Left Content</label>
		<input type="text" name="txtleft" id="txtleft" />
		<button id="btnSaveleft">Save</button>
	</div>
    <!-- LEFT FORM -->
    <!-- RIGHT FORM -->
    <div id="rightForm">
        <label for="txtright">Right Content</label>
        <input type="text" name="txtright" id="txtright" />
        <button id="btnSaveright">Save</button>
     </div>
    <!-- RIGHT FORM -->
</body>

</html>
