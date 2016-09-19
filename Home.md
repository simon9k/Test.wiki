Welcome to the Test wiki!
@{
    ViewBag.Title = "Home Page";
}
<script type="text/javascript">

    var mathItem = "3+6 = ";
    var mathAnswer = "9";

    function MathCheck(x)
    {
        var y = document.getElementById(x).value;
        document.getElementById("MathItem").innerHTML = mathItem;
        if (y == mathAnswer) {
            document.getElementById("MathCheck").innerHTML = "OK";
        } else {
            document.getElementById("MathCheck").innerHTML = "False";
        }
        
    }


</script>

<div class="jumbotron">
    <h1>ASP.NET</h1>
    <p class="lead">ASP.NET is a free web framework for building great Web sites and Web applications using HTML, CSS and JavaScript.</p>
    <p><a href="http://asp.net" class="btn btn-primary btn-lg">Learn more &raquo;</a></p>
</div>

<div class="row">
    <div class="col-md-4">
        <h2>Getting started</h2>
        <p>
            ASP.NET MVC gives you a powerful, patterns-based way to build dynamic websites that
            enables a clean separation of concerns and gives you full control over markup
            for enjoyable, agile development.
            
            <h3>Little Math</h3>
            <div class="MathItem">
                <label class="MathItem" id="MathItem">99</label>
                <input class="MathAnswer" id="myID" type="text"  value="" onchange="MathCheck(this.id)"/>
                <label class="MathCheck" id="MathCheck"></label>
            </div>
            
        </p>
        <p><a class="btn btn-default" href="http://go.microsoft.com/fwlink/?LinkId=301865">Learn more &raquo;</a></p>
    </div>
    <div class="col-md-4">
        <h2>Get more libraries</h2>
        <p>NuGet is a free Visual Studio extension that makes it easy to add, remove, and update libraries and tools in Visual Studio projects.</p>
        <p><a class="btn btn-default" href="http://go.microsoft.com/fwlink/?LinkId=301866">Learn more &raquo;</a></p>
    </div>
    <div class="col-md-4">
        <h2>Web Hosting</h2>
        <p>You can easily find a web hosting company that offers the right mix of features and price for your applications.</p>
        <p><a class="btn btn-default" href="http://go.microsoft.com/fwlink/?LinkId=301867">Learn more &raquo;</a></p>
    </div>
</div>
