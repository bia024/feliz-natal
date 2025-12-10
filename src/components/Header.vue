<script setup> 
    import ImgArvore from '../assets/arvore.png'
    import ImgViscos from '../assets/viscos.png'
</script>
<template>
    <header>
    <img :src="ImgArvore" alt="Árvore de Natal" />
    <h1>Feliz Natal!!!!</h1>
    <nav class="main-nav">
        <ul class="nav-list">
            <li class="nav-item"><a class="nav-link" href="#">Início</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Curiosidades</a></li>
            <li class="nav-item"><a class="nav-link" href="#">Galeria</a></li>
        </ul>
    </nav>
    </header>
</template>
<style scoped>
header {
    background-image: url(../assets/viscos.png);
    background-color: #8B1414;
    background-size: cover;
    display: flex;
    align-items: center;
    justify-content: space-between;
     font-family: "Great Vibes", cursive;
}

.main-nav {
    width: 60%;
}

.nav-list {
    display: flex;
    justify-content: space-evenly;
    font-size: 2rem;
    list-style: none;
    padding: 0;
    margin: 0;
}

.nav-item {
    color: #fff;
    text-shadow: 2px 2px 4px #000000;
}
.nav-link {
    color: inherit;
    text-decoration: none;
}
header img {
    height: 6rem;
}
h1 {
    color: #fff;
    font-size: 2rem;
    text-shadow: 2px 2px 4px #000000;
}
</style>