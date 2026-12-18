<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/clwqk5bkm.css';
import '../../css/f/feuzsibfy.css';
import '../../css/d/d25g42b8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="clwqk5bkm"/><path class="feuzsibfy"/><circle class="d25g42b8f"/><line x1="7.93" x2="9.75" y1="10.55" y2="10"/><line x1="16.07" x2="14.25" y1="10.55" y2="10"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hair-straightener" /></template>
