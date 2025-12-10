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
            <a href="#" target="_blank" rel="noopener noreferrer"><img :src="ImgLinkedIn" alt="LinkedIn" /></a>
            <a href="#" target="_blank" rel="noopener noreferrer"><img :src="ImgInstagram" alt="Instagram" /></a>
            <a href="#" target="_blank" rel="noopener noreferrer"><img :src="ImgGitHub" alt="GitHub" /></a>
        </div>
        <div class="info-text">
            <p>Nome do Aluno: Bianca Caetano</p>
            <p>Nome dos Instrutor(a)</p>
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

    .social-icons {
        display: flex;
        /* gap: 1rem; */

        img {
            height: 3rem;
        }
    }

    footer div:last-child img {
        height: 9rem;
    }
</style>