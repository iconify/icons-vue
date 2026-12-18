<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wj6e-unvw.css';
import '../../css/c/c_npl4bno.css';
import '../../css/g/gx584wx1g.css';
import '../../css/b/bud_9_bew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wj6e-unvw"/><line x1="6" x2="18" y1="12" y2="12"/><circle class="c_npl4bno"/><circle class="gx584wx1g"/><circle class="bud_9_bew"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:domino" /></template>
