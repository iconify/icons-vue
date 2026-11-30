<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s4mi5qfth.css';
import '../../css/s/stqcb1s1d.css';
import '../../css/d/d9q8a5b6e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s4mi5qfth"/><path class="stqcb1s1d"/><path class="d9q8a5b6e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:numbers" /></template>
