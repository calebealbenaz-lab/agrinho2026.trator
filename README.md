<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Trator Plantando - Projeto Agrinho</title>

  <style>
    body{
      margin:0;
      overflow:hidden;
      background: linear-gradient(#6ec6ff, #c8f0ff);
      font-family: Arial, sans-serif;
    }

    .campo{
      position:absolute;
      bottom:0;
      width:100%;
      height:35%;
      background:#4caf50;
      border-top:6px solid #2e7d32;
    }

    .terra{
      position:absolute;
      bottom:0;
      width:100%;
      height:15%;
      background:#6d4c41;
    }

    .trator{
      position:absolute;
      bottom:110px;
      left:-300px;
      width:260px;
      height:120px;
      animation: mover 12s linear infinite;
    }

    .corpo{
      position:absolute;
      width:170px;
      height:70px;
      background:red;
      border-radius:10px;
      top:20px;
      left:50px;
      border:4px solid #b71c1c;
    }

    .cabine{
      position:absolute;
      width:70px;
      height:60px;
      background:#90caf9;
      border:4px solid #1565c0;
      top:-20px;
      left:110px;
      border-radius:8px;
    }

    .roda{
      position:absolute;
      background:#212121;
      border-radius:50%;
      border:6px solid #616161;
      animation: girar 1s linear infinite;
    }

    .roda.grande{
      width:70px;
      height:70px;
      bottom:-10px;
      left:150px;
    }

    .roda.pequena{
      width:50px;
      height:50px;
      bottom:0;
      left:20px;
    }

    .planta{
      position:absolute;
      width:8px;
      height:25px;
      background:green;
      border-radius:10px;
      bottom:90px;
      animation: crescer 2s infinite alternate;
    }

    .sol{
      position:absolute;
      top:40px;
      right:60px;
      width:100px;
      height:100px;
      background:yellow;
      border-radius:50%;
      box-shadow:0 0 40px yellow;
    }

    h1{
      position:absolute;
      top:20px;
      left:20px;
      color:#1b5e20;
      background:white;
      padding:10px 20px;
      border-radius:10px;
    }

    @keyframes mover{
      0%{
        left:-300px;
      }

      100%{
        left:110%;
      }
    }

    @keyframes girar{
      from{
        transform:rotate(0deg);
      }

      to{
        transform:rotate(360deg);
      }
    }

    @keyframes crescer{
      from{
        transform:scaleY(0.8);
      }

      to{
        transform:scaleY(1.2);
      }
    }
  </style>
</head>

<body>

  <h1>Projeto Agrinho - Agricultura Sustentável</h1>

  <div class="sol"></div>

  <div class="campo"></div>
  <div class="terra"></div>

  <div class="trator">

    <div class="corpo"></div>
    <div class="cabine"></div>

    <div class="roda pequena roda"></div>
    <div class="roda grande roda"></div>

  </div>

  <!-- Plantas -->
  <div class="planta" style="left:150px;"></div>
  <div class="planta" style="left:250px;"></div>
  <div class="planta" style="left:350px;"></div>
  <div class="planta" style="left:450px;"></div>
  <div class="planta" style="left:550px;"></div>
  <div class="planta" style="left:650px;"></div>
  <div class="planta" style="left:750px;"></div>
  <div class="planta" style="left:850px;"></div>
  <div class="planta" style="left:950px;"></div>

</body>
</html>
