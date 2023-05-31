<!DOCTYPE html>
<html>

<head>
    <style>
        body {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background-image: url('GridArt_20230531_061404477.JPG');
            /* Update the URL to the correct location */
            background-repeat: no-repeat;
            background-size: cover;
            background-position: center;
        }
        
        .heart {
            position: relative;
            width: 200px;
            height: 200px;
        }
        
        .heart::before,
        .heart::after {
            position: absolute;
            content: '';
            left: 100px;
            top: 0;
            width: 100px;
            height: 160px;
            background-color: red;
            border-radius: 100px 100px 0 0;
            transform: rotate(-45deg);
            transform-origin: 0 100%;
        }
        
        .heart::after {
            left: 0;
            transform: rotate(45deg);
            transform-origin: 100% 100%;
        }
        
        .name {
            color: rgb(5, 5, 103);
            font-size: 80px;
            font-weight: bold;
            text-align: center;
        }
    </style>
</head>

<body>
    <div class="container">
        <div class="name">menna</div>
        <div class="heart"></div>
    </div>
</body>

</html>