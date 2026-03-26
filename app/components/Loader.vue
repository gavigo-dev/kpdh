<template>
    <div class="main">
        <div class="overlay"></div>
        <Lights />
        <HuntrixLogo class="-mt-50 md:mt-0" height="200" animated />
    </div>
</template>

<script setup>
import HuntrixLogo from '~/components/svg/HuntrixLogo.vue'
import Lights from '~/components/svg/Lights.vue'
</script>

<style>
.main {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100vw;
    height: 100vh;
    position: fixed;
    top: 0;
    left: 0;
    background: linear-gradient(#a272e2, #3cc6f0);
}
.overlay {
    /* background-image: repeating-linear-gradient(
        -90deg,
        #606dbc30,
        #606dbc30 50px,
        #46529830 50px,
        #46529830 100px
    ); */
    z-index: -100;
    background-image: repeating-conic-gradient(
        at 50% 300%,
        #606dbc02 0deg 3deg,
        #46529820 3deg 6deg
    );
    filter: blur(5px);
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100vw;
    height: 100vh;
    position: fixed;
    top: 0;
    left: 0;
}
</style>
