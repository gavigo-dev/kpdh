<template>
    <Loader />
</template>

<script setup>
import Loader from '~/components/Loader.vue'

onMounted(() => {
    document.onclick = (event) => {
        let x = event.pageX
        let y = event.pageY

        let span = document.createElement('span')
        span.classList.add('click-effect')
        span.style.left = x + 'px'
        span.style.top = y + 'px'
        document.body.appendChild(span)

        setTimeout(() => {
            span.remove()
        }, 500)
    }
})
</script>

<style>
.click-effect {
    position: absolute;
    width: 100px;
    height: 100px;
    border-radius: 100px;
    /* border: 3px solid white; */
    background-image: repeating-radial-gradient(
        transparent 5%,
        #fafafa55 2%,
        transparent 15%,
        transparent 29%,
        #fafafa55 33%
    );
    margin-top: -50px;
    margin-left: -50px;
    animation: clickEffect 0.5s linear;
}

@keyframes clickEffect {
    0% {
        opacity: 0;
        transform: scale(0.6);
    }
    20% {
        opacity: 0.6;
    }
    80% {
        opacity: 0.2;
    }
    100% {
        opacity: 0;
        transform: scale(1.3);
    }
}
</style>
