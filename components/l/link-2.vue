<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d4p0zrbcf.css';
import '../../css/h/hldo3t_ml.css';
import '../../css/f/fm3jhdoaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d4p0zrbcf"/><path class="hldo3t_ml"/><path class="fm3jhdoaf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:link-2" /></template>
