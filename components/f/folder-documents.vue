<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrfkiabvu.css';
import '../../css/p/pe5j7tbxk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wrfkiabvu"/><path class="pe5j7tbxk"/><line x1="10.5" x2="13.5" y1="13.25" y2="13.25"/><line x1="10.5" x2="13.5" y1="15.75" y2="15.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:folder-documents" /></template>
