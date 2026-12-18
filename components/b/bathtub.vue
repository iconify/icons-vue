<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qb07acbtt.css';
import '../../css/l/l_vmin4rb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qb07acbtt"/><line x1="3" x2="21" y1="12" y2="12"/><line x1="7.5" x2="6.5" y1="18.5" y2="20.75"/><line x1="16.5" x2="17.5" y1="18.5" y2="20.75"/><path class="l_vmin4rb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bathtub" /></template>
