<script setup> 
    import ImgArvore from '../assets/arvore.png'
    import ImgViscos from '../assets/viscos.png'
</script>
<template>
    <header>
    <img :src="ImgArvore" alt="Árvore de Natal" />
    <h1>Feliz Natal!!!!</h1>
    <nav>
        <ul>
            <li>Início</li>
            <li>Curiosidades</li>
            <li>Galeria</li>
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
     nav {
        width: 60%;
        
        ul {
            display: flex;
            justify-content: space-evenly;
            font-size: 2rem;
            li {
                list-style: none;
                color: #fff;
                text-shadow: 2px 2px 4px #000000;
            }
        }
     }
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