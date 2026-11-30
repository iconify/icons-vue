<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m_jwnwxld.css';
import '../../css/a/azj37obeu.css';
import '../../css/u/uxoar_31z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m_jwnwxld"/><path class="azj37obeu"/><path class="uxoar_31z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:power-duotone" /></template>
