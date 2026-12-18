<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/j98j2abri.css';
import '../../css/y/y1ol8tb4z.css';
import '../../css/k/k4_i-gvol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j98j2abri"/><rect class="y1ol8tb4z"/><line x1="3" x2="10.5" y1="13.5" y2="13.5"/><line x1="13.5" x2="21" y1="13.5" y2="13.5"/><line x1="6" x2="18" y1="5.5" y2="5.5"/><path class="k4_i-gvol"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:product-compare" /></template>
