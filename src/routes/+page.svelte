<script lang="ts">
    import { goto } from '$app/navigation';

  function play() {
    goto('/jogar'); // navegação limpa, sem reload
  }
</script>
<header>
    <head>
        <title>Error 404</title>
    </head>
    <div class='error_posicao'>
        <img class='error404' src="images/Error 404 -.png" alt="">
    </div>
    <br><br><br>
    <h1>
        <a class="about" href="/sobre"> </a>
        <img class='notfound' src="images/not found.png" alt="">
    </h1>
</header>
<br><br><br><br><br><br><br>
<img class='monstro' src="images/monstro.png" alt="">
<div class="play_posicao">
    <a class="play_button" href="/jogar"> </a>
</div>
<br />
