<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/eg64cpb2g.css';
import '../../css/w/wzbtc512b.css';
import '../../css/r/ry8v7ffhn.css';
import '../../css/n/nqrvro0uy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="eg64cpb2g"/><path class="wzbtc512b"/><path class="ry8v7ffhn"/><path class="wzbtc512b"/><path class="nqrvro0uy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle-gauge-duotone" /></template>
