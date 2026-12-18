<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l9iabybwx.css';
import '../../css/s/s-glhdf7j.css';
import '../../css/m/mexwz09xb.css';
import '../../css/s/s9wv27hkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l9iabybwx"/><line x1="9" x2="15" y1="15" y2="15"/><circle class="s-glhdf7j"/><circle class="mexwz09xb"/><circle class="s9wv27hkq"/><line x1="3" x2="7.5" y1="6.5" y2="6.5"/><line x1="5.25" x2="5.25" y1="6.5" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:race-car" /></template>
