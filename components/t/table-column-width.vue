<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wcfb1jwjl.css';
import '../../css/r/re0w08bxb.css';
import '../../css/g/ggz7-0wly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wcfb1jwjl"/><line x1="3" x2="21" y1="15" y2="15"/><line x1="12" x2="12" y1="3" y2="21"/><line x1="9.5" x2="5.5" y1="5" y2="5"/><path class="re0w08bxb"/><line x1="14.5" x2="18.5" y1="5" y2="5"/><path class="ggz7-0wly"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-column-width" /></template>
