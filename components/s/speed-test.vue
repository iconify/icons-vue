<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x2slb9y3g.css';
import '../../css/n/nxcjk5gco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x2slb9y3g"/><circle class="nxcjk5gco"/><line x1="13.12" x2="15.86" y1="12.66" y2="9.4"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:speed-test" /></template>
