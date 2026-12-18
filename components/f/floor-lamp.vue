<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ncr15lbag.css';
import '../../css/m/mskls4bft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ncr15lbag"/><line x1="12" x2="12" y1="7.5" y2="19.5"/><path class="mskls4bft"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:floor-lamp" /></template>
