<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Media Queries</title>


    <style>
      div{
        width: 100px;
        height: 100px;
        border: 2px solid gray;
        background-color: yellow;
        margin: 20px;
        padding: 20px;
        display: inline-block;
      }
      @media (min-width:0px) and (max-width:500px) {
        div{
          background-color: red;
          display: block;
          margin: 30px auto;
        }
      }
      @media (min-width:501px) and (max-width:800px) {
        div{
          background-color: green;
          display:inline-block;
          margin: 30px ;
        }
      }
    </style>
  </head>
  <body>
    <div class="box1"></div>
    <div class="box2"></div>
    <div class="box3"></div>
    <div class="box3"></div>
    <div class="box3"></div>
  </body>
</html>


<!-- 

Media Queries -- Responsive 
  0-500{

  img :
  text : 
  } 

  max-width min-width



-->