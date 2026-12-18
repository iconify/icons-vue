<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fbyh-mbqv.css';
import '../../css/c/c771903ds.css';
import '../../css/w/w0mvx_plu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fbyh-mbqv"/><rect class="c771903ds"/><path class="w0mvx_plu"/><line x1="14.75" x2="14.75" y1="14.5" y2="17.5"/><line x1="8" x2="8" y1="14.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pencil-case" /></template>
