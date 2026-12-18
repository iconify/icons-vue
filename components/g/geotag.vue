<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/os7_yv9mf.css';
import '../../css/s/spapblb_s.css';
import '../../css/k/kl2x9obnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="os7_yv9mf"/><circle class="spapblb_s"/><path class="kl2x9obnz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:geotag" /></template>
