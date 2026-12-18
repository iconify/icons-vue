<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wkiam2byd.css';
import '../../css/l/lzto0n_nf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wkiam2byd"/><line x1="8.5" x2="15.5" y1="5.5" y2="5.5"/><line x1="5.5" x2="18.5" y1="18.5" y2="18.5"/><line x1="3.75" x2="17.5" y1="12" y2="12"/><path class="lzto0n_nf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:car-jack" /></template>
