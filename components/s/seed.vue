<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uhleo5b6p.css';
import '../../css/y/yqmfts9fc.css';
import '../../css/b/bnotl1bth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uhleo5b6p"/><path class="yqmfts9fc"/><line x1="12" x2="12" y1="10" y2="7"/><path class="bnotl1bth"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:seed" /></template>
