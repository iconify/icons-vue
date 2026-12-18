<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kzc10ubdt.css';
import '../../css/c/cmx94b6je.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kzc10ubdt"/><circle class="cmx94b6je"/><line x1="6.5" x2="9.5" y1="11" y2="11"/><line x1="6.5" x2="9.5" y1="14.5" y2="14.5"/><line x1="6" x2="6" y1="18" y2="20.5"/><line x1="18" x2="18" y1="18" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:projector" /></template>
