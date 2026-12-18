<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/undxjch9f.css';
import '../../css/v/v-ism6bsv.css';
import '../../css/k/km_dgrbnt.css';
import '../../css/j/j9bg-8bwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="undxjch9f"/><circle class="v-ism6bsv"/><circle class="km_dgrbnt"/><circle class="j9bg-8bwo"/><line x1="10" x2="14" y1="18.25" y2="18.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:remote-control" /></template>
