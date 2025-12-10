<script setup>
    import ImgLinkedIn from '../assets/linkedin.png'
    import ImgInstagram from '../assets/instagram.png'
    import ImgGitHub from '../assets/github.png'
    import ImgViscos from '../assets/viscos.png'
    import ImgPresentes from '../assets/presentes.png'
</script>
<template>
    <footer>
        <div class="social-icons">
            <img :src="ImgLinkedIn" alt="LinkedIn" />
            <img :src="ImgInstagram" alt="Instagram" />
            <img :src="ImgGitHub" alt="GitHub" />
        </div>
        <div class="info-text">
            <p>Nome do Aluno: Bianca Caetano</p>
            <p>Nome dos Instrutor(a): Carol e Kleber</p>
            <p>Nome dos facilitadores </p>
            <p>Layout criado para fim natalísticos na escola vai na web</p>
        </div>
        <div>
            <img :src="ImgPresentes" alt="Presentes">
        </div>
    </footer>
</template>
<style scoped>
    footer {
        background-image: url(../assets/viscos.png);
        background-color: #8B1414;
        background-size: cover;
        display: flex;        
        justify-content: space-evenly;
        align-items: center;
        color: #fff;
        text-align: center;
    }

    .social-icons img {
        height: 4rem;
    }

    footer div:last-child img {
        height: 6rem;
    }
</style>