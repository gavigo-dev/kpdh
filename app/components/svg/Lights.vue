<template>
    <div class="lights">
        <div
            v-for="(i, idx) in starsLayers"
            :key="idx"
            class="star-layer"
            :style="`animation-duration: ${i.animDur}s;`"
        >
            <div v-for="j in 3" :key="j" class="stars">
                <div class="stars-box">
                    <div
                        :style="`box-shadow: ${i.boxShadow};
                    width: ${i.size}px;
                    height: ${i.size}px;`"
                    />
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
defineProps({
    animated: { type: Boolean, default: false }
})

const starsLayers = ref([
    {
        size: 3,
        quantidade: 100,
        animDur: 130,
        boxShadow: ''
    },
    {
        size: 4,
        quantidade: 60,
        animDur: 90,
        boxShadow: ''
    },
    {
        size: 6,
        quantidade: 20,
        animDur: 50,
        boxShadow: ''
    }
])

function gerarBoxShadow(x, s) {
    const coordenadas = []

    for (let i = 0; i < x; i++) {
        const ponto = {
            x: parseInt(Math.random() * 100),
            y: parseInt(Math.random() * 100)
        }
        coordenadas.push(ponto)
    }
    const result = coordenadas
        .map((c) => `${c.x}vw ${c.y}vh ${s - 1}px #fff`)
        .join(', ')
    // console.log(result);

    return result
}

onMounted(() => {
    for (const star of starsLayers.value) {
        star.boxShadow = gerarBoxShadow(star.quantidade, star.size)
    }
})
</script>

<style scoped>
@keyframes slideup {
    100% {
        transform: translateY(-66.66%);
    }
}
.star-layer {
    position: fixed;
    top: 0;
    left: 0;
    animation-name: slideup;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
}

.stars {
    height: 100vh;
}
</style>
