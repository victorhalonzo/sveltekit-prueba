<script>
    import {onMount} from "svelte"

    let carrusel;

    onMount(async()=>{
        const module=await import("svelte-carousel")
        carrusel=module.default
    })

    let imagenes=[
        {
            image:"https://cdn.pixabay.com/photo/2015/01/25/21/17/landscapes-612094_1280.jpg"
        },
        {
            image:"https://cdn.pixabay.com/photo/2016/08/18/02/07/landscape-1602016_1280.jpg"
        },
        {
            image: "https://cdn.pixabay.com/photo/2019/09/07/02/25/city-4457801_1280.jpg"
        }
    ]
</script>

<div class="contenedor-carrusel">
    <svelte:component this={carrusel} autoplay autoplayDuration={2000}>
        {#each imagenes as item}
            <img src={item.image} alt="imagen">
        {/each}
    </svelte:component>
</div>

<style>
.contenedor-carrusel {
    max-width: 600px;
    margin: 0 auto;
}

img {
    width: 100%;
    height: auto;
}
</style>
