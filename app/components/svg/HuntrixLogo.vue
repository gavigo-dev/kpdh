<template>
    <svg class="logo" :class="animated && 'animated'" viewBox="0 0 1000 1000">
        <defs>
            <mask id="mask1">
                <rect x="0" y="0" width="1000" height="1000" fill="white" />
                <rect x="0" y="360" width="1000" height="260" fill="black" />
            </mask>
        </defs>

        <g mask="url(#mask1)">
            <g
                id="paths"
                transform-origin="500 500"
                fill="none"
                stroke="white"
                stroke-width="30"
            >
                <g class="follow">
                    <rect
                        width="400"
                        height="800"
                        x="300"
                        y="100"
                        rx="200"
                        ry="200"
                    />
                    <line x1="500" y2="100" x2="500" y1="900" />
                </g>
                <g
                    class="follow"
                    transform="rotate(90)"
                    transform-origin="500 500"
                >
                    <rect
                        width="400"
                        height="800"
                        x="300"
                        y="100"
                        rx="200"
                        ry="200"
                    />
                    <line x1="500" y2="100" x2="500" y1="900" />
                </g>

                <g class="follow">
                    <path
                        d="M 600,130 L 600,600 L 130,600 M 400,870 L 400,400 L 870,400"
                    />
                </g>
            </g>
        </g>

        <image
            id="huntrix-logo"
            href="/img/huntrix-logo.svg"
            x="0"
            y="0"
            height="1000"
            width="1000"
        />
    </svg>
</template>

<script setup>
defineProps({
    animated: { type: Boolean, default: false }
})
</script>

<style scoped>
@keyframes follow {
    0% {
        stroke-dashoffset: 2100px;
    }
    50% {
        stroke-dashoffset: 0px;
    }
    100% {
        stroke-dashoffset: -2100px;
    }
}

@keyframes idle {
    0% {
        transform: scale(1);
    }
    50% {
        transform: scale(1.1);
    }
    100% {
        transform: scale(1);
    }
}

@keyframes opac {
    0% {
        opacity: 0.5;
    }
    30% {
        opacity: 1;
    }
    70% {
        opacity: 1;
    }
    100% {
        opacity: 0.5;
    }
}

.logo.animated .follow {
    stroke-dasharray: 2100px;
    stroke-dashoffset: 0px;
    stroke-linecap: round;
    animation: follow 2s linear infinite;
}
.follow:nth-child(2) {
    stroke-dashoffset: 2100px;
    animation-delay: 0.2s;
}
.follow:nth-child(3) {
    stroke-dashoffset: 2100px;
    animation-delay: 0.5s;
    animation-duration: 2.5s;
}

.logo {
    opacity: 0.8;
}

.logo.animated {
    animation: idle 4s linear infinite;
}

.logo text {
    font-family: 'Huntrix Main';
    font-size: 200px;
    fill: white;
    stroke-width: 1px;
}
.logo.animated #paths,
.logo.animated #huntrix-logo {
    animation: opac 4s linear infinite;
}
.logo.animated #huntrix-logo {
    opacity: 0.1;
    animation-delay: 0.2s;
}
</style>
