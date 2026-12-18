<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p9i65vbiq.css';
import '../../css/q/qs1k0sb1a.css';
import '../../css/v/vj66xeeqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="p9i65vbiq"/><path class="qs1k0sb1a"/><rect class="vj66xeeqn"/><line x1="15" x2="18.75" y1="6.75" y2="6.75"/><line x1="10.25" x2="14.5" y1="15.25" y2="11"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:teacher" /></template>
