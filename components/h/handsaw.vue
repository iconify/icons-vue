<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/swfa6byma.css';
import '../../css/u/uhs9cob_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="swfa6byma"/><rect class="uhs9cob_v"/><line x1="17.5" x2="17.5" y1="8.5" y2="13"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:handsaw" /></template>
