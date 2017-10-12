No1
find the weather:
main code:

<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>My weather search App</title>
    <meta name="description" content="">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="app.css">


</head>

<body class="body">

<div ng-controller="View1Ctrl" style="top: 200px">
    <div class="menu" id="div_SearchContainer">
        <h1 align="absolute" style="text-align: center; color: dodgerblue">What's the weather today?</h1>
        <input type="number" id="txt_placeName" placeholder="Which Zip-Code you are looking for?"
               style="margin-left: 425px"/>

        <br/><button id="btn_getReview" ng-click="getVenues()" style="margin-left: 380px">Get The Weather</button>
    </div>

    <div id="div_VenueList">
        <ul>
            <li ng-repeat="weather in venueList"
                style="font-size: x-large; color: #5e5e5e; text-align: center; list-style: none">
                <u>{{weather.main}}</u>
            </li>
        </ul>

    </div>
    <div align="center">
        <img src="1.png">
    </div>

</div>

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.4/angular.min.js"></script>
<script src="app.js"></script>

js:
angular.module('myApp', [])
    .controller('View1Ctrl', function ($scope, $http) {
        $scope.venueList = new Array();
        $scope.getVenues = function () {
            var placeEntered = document.getElementById("txt_placeName").value;
            if (placeEntered != null && placeEntered != "") {
                //This is the API that gives the list of venues based on the place and search query.
                var handler = $http.get("http://api.openweathermap.org/data/2.5/weather?zip="+placeEntered+",us&appid=c980f7ddb8c5ca2f05c0fc0691ab4259");


                handler.success(function (data) {

                    if (data != null && data.weather != null && data.weather != undefined ) {
                        // Tie an array named "venueList" to the scope which is an array of objects.
                        // Each object should have key value pairs where the keys are "name", "id" , "location" and values are their corresponding values from the response
                        // Marks will be distributed between logic, implementation and UI
                        for(i=0;i<=data.weather.length;i++){
                            $scope.venueList[i]={"main": data.weather[i].main

                            };

                        }


                    }
                })
                handler.error(function (data) {
                    alert("Error code,try again!");
                });
            }
        }
    });
result:
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/w-3-1.png)
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/w-3-2.png)

No2: Api finder:
main code:
<script src="http://d3js.org/d3.v3.min.js"></script>
<script>
    var width = 960,
        height = 500

    var svg = d3.select("body").append("svg")
        .attr("width", width)
        .attr("height", height);

    var force = d3.layout.force()
        .gravity(0.05)
        .distance(100)
        .charge(-100)
        .size([width, height]);

    d3.json("map.json", function(error, json) {
        if (error) throw error;

        force
            .nodes(json.nodes)
            .links(json.links)
            .start();

        var link = svg.selectAll(".link")
            .data(json.links)
            .enter().append("line")
            .attr("class", "link");

        var node = svg.selectAll(".node")
            .data(json.nodes)
            .enter().append("g")
            .attr("class", "node")
            .call(force.drag);

        node.append("image")
            .attr("xlink:href", "1.png")
            .attr("x", -8)
            .attr("y", -8)
            .attr("width", 16)
            .attr("height", 16);

        node.append("text")
            .attr("dx", 12)
            .attr("dy", ".35em")
            .text(function(d) { return d.name });

        force.on("tick", function() {
            link.attr("x1", function(d) { return d.source.x; })
                .attr("y1", function(d) { return d.source.y; })
                .attr("x2", function(d) { return d.target.x; })
                .attr("y2", function(d) { return d.target.y; });

            node.attr("transform", function(d) { return "translate(" + d.x + "," + d.y + ")"; });
        });
    });
</script>

The api are from the twitter
I download the information and save as an json file.

result:
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/w-3-3.png)
