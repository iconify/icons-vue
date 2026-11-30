<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x9chqz2wy.css';
import '../../css/w/w9hlx7bwi.css';
import '../../css/m/m-t_dfbvg.css';
import '../../css/e/eob2zbc5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x9chqz2wy"/><path class="w9hlx7bwi"/><path class="m-t_dfbvg"/><path class="eob2zbc5p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:venus-filled" /></template>
