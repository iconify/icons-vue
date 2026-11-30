<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aksbol4aw.css';
import '../../css/e/etipas-ki.css';
import '../../css/j/jftyd1lgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="aksbol4aw"/><path class="etipas-ki"/><path class="jftyd1lgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:goal" /></template>
