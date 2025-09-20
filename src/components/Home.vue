<script setup>
const games = [
  {
    id: 1,
    title: "Glittler Unicorn",
    desc: "jogo de labirinto com fases infinitas, no desktop a bolinha move-se as setas (teclado) e no mobile move-se com sensor de movimento.",
    img: "/images/6.png",
    link: "https://game-glittler-unicorn.vercel.app"
  },
  {
    id: 2,
    title: "Geometric game",
    desc: "precisa selecionar as formas em movimento de acordo com a forma principal. A cada fase uma forma diferente.",
    img: "/images/Flores.png",
    link: "https://geometric-game-nine.vercel.app"
  },
  {
    id: 3,
    title: "Purple Bubbles",
    desc: "A bolinha principal (branca) preciso buscar as demais coloridas, e evitar o contato com os cubos. Para ativar o sensor (mobile) clique na tela.",
    img: "/images/c2d3740292f022d116ebd6af34e57c02.jpg",
    link: "https://purple-bubbles.vercel.app"
  },
  {
    id: 4,
    title: "Bolinhas Coloridas",
    desc: "Evitar a colisão da bolinha principal (branca) com as demais.",
    img: "/images/4527035dd898cc67d3322160d537d23d.jpg",
    link: "https://game-bolinhas-coloridas.vercel.app"
  },
  {
    id: 5,
    title: "Sky Bounce",
    desc: "Deve evitar que a bolinha caia no abismo; No mobile com sensor de movimento. Obs: jogo em construção",
    img: "/images/hellokitty.jpg",
    link: "https://sky-bounce.vercel.app"
  }
]
</script>

<template>
  <section>
    <ul>
      <li v-for="game in games" :key="game.id" class="card" >
        <div class="card-bg" :style="{ backgroundImage: `url(${game.img})` }"></div>
        <div class="overlay">
          <div class="descricao">
            <h2>{{ game.title }}</h2>
            <p>{{ game.desc }}</p>
          </div>
          <a :href="game.link" class="btn" target="_blank" rel="noopener">Iniciar</a>          <!-- <router-link :to="`/jogo/${game.id}`" class="btn">Iniciar</router-link> -->
        </div>
      </li>
    </ul>
  </section>
</template>

<style scoped>
section {
  display: flex;
  place-content: center;

  ul {
  padding: 0 1rem;
  
  .card {
    position: relative;
    list-style: none;
    display: flex;
    width: 800px;
    height: 115px;
    margin-top: 3rem;
    border-radius: 30px;
    place-content: center;
    overflow: hidden;

    @media (max-width: 768px){
      width: 350px;
    }
}
  .card-bg {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-size: cover;
      background-position: center;
      filter: brightness(50%);
      z-index: 1;
}
  .overlay {
    color: rgb(255, 255, 255);
    z-index: 2;
    display: grid;
    grid-template-columns: 570px 100px;

    @media (max-width: 768px){
      grid-template-columns: 240px 90px;
    }

    h2 {
      font-size: 32px;
      margin: 12px 0px 8px;
      font-weight: 300;

      @media (max-width: 768px){
      font-size: 1rem;
      }
    }

    p {
      font-size: 16px;
      font-weight: 200;

      @media (max-width: 768px){
      font-size: 0.7rem;
      }
    }

    a {
      margin-top: 40px;
      width: 118px;
      height: 35px;
      border-radius: 20px;
      border: none;
      color: white;
      font-size: 16px;
      font-weight: 300;
      cursor: pointer;
      text-align: center;
      place-content: center;
      text-decoration: none;
      background-color: #FF529D;

      @media (max-width: 768px){
      font-size: 0.7rem;
      width: 80px;
      height: 35px;
      }
    }
  }
  }
}




</style>
