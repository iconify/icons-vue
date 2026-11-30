<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mwqr4kgso.css';
import '../../css/f/f0y2g3sqv.css';
import '../../css/x/xsrkaypet.css';
import '../../css/w/wneoubc6n.css';
import '../../css/y/y-3c3urtr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mwqr4kgso"/><path class="f0y2g3sqv"/><path class="xsrkaypet"/><path class="wneoubc6n"/><path class="y-3c3urtr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:salad-filled" /></template>
