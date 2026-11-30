<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a6tpycbpp.css';
import '../../css/b/bxgn21bls.css';
import '../../css/g/gcalxb98a.css';
import '../../css/q/qtxvlht3c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a6tpycbpp"/><path class="bxgn21bls"/><path class="gcalxb98a"/><path class="qtxvlht3c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yen" /></template>
