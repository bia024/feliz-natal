<script setup>
import ImgNoel from "../assets/noel.jpg";
import ImgArvore from "../assets/arvore.png";
import ImgCristal from "../assets/cristal.png";
import ImgCidade from "../assets/cidade-enfeitada.jpg";
import ImgRua from "../assets/rua-enfeitada.jpg";
import ImgPraca from "../assets/praca-natalina.png";
</script>
<template>
  <main>
    <section>
      <img :src="ImgNoel" alt="Papai Noel" />
    </section>
    <!-- <section class="arvore-section">
      <img :src="ImgArvore" alt="Árvore de Natal decorada" />
      <div>
        <p>
          A tradição da árvore de Natal começou no século XVI, na Alemanha. As
          árvores eram decoradas com maçãs, nozes e outras comidas. Com o tempo,
          a tradição se espalhou pelo mundo e as decorações se tornaram mais
          elaboradas, incluindo luzes e ornamentos.
        </p>
      </div>
    </section> -->
    <section class="info-section">
      <div>
        <img :src="ImgCristal" alt="Cristal de Neve" />
      </div>
      <div>
        <p class="paragrafo-cristal">
          A origem do globo de neve é incerta, mas acredita-se que tenha surgido
          na Europa no século XIX, tornando-se um símbolo de magia, afeto e
          encantamento, especialmente no Natal, trazendo um toque de nostalgia e
          maravilha para as celebrações e encantando gerações ao redor do mundo.
        </p>
      </div>
    </section>
    <section class="ultima-section">
      <figure>
        <img :src="ImgCidade" alt="Cidade Enfeitada" />
      </figure>
      <figure>
        <img :src="ImgRua" alt="Rua Enfeitada" />
      </figure>
      <figure>
        <img :src="ImgPraca" alt="Praça Natalina" />
      </figure>
    </section>
  </main>
</template>
<style scoped>
main section img {
  max-width: 100%;
  height: auto;
  display: block;
}

.arvore-section,
.info-section {
  display: flex;
  align-items: center;
  padding: 2rem;
  gap: 2rem;
}

.info-section {
  background-image: url(../assets/viscos.png);
  background-color: #8b1414;
  background-size: cover;
  justify-content: space-between;
  p {
    color: #fff;
  }
}

.arvore-section div,
.info-section div {
  flex: 1;
  text-align: center;
}

.arvore-section img,
.info-section img {
  border-radius: 0.5rem;
}

.ultima-section {
  display: flex;
  gap: 1rem;
  padding: 1rem;
  background-color: #f2e2c4;
  align-items: center;
}

.ultima-section figure {
  flex: 1;
  text-align: center;
}
</style>
