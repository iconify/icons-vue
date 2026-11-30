<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s7dgkop2y.css';
import '../../css/k/kw9vwzbec.css';
import '../../css/w/wzwe89bpc.css';
import '../../css/u/ubqedtzco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s7dgkop2y"/><path class="kw9vwzbec"/><path class="wzwe89bpc"/><path class="ubqedtzco"/><path class="kw9vwzbec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-user-duotone" /></template>
