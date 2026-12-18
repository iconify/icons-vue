<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/ql3ovbcxp.css';
import '../../css/o/oy_xxhb2n.css';
import '../../css/q/qe0p1sbxm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ql3ovbcxp"/><circle class="oy_xxhb2n"/><circle class="qe0p1sbxm"/><line x1="5.5" x2="5.5" y1="7.25" y2="10.25"/><line x1="5.5" x2="5.5" y1="13.75" y2="16.75"/><line x1="10" x2="20.5" y1="5.5" y2="5.5"/><line x1="10" x2="18" y1="12" y2="12"/><line x1="10" x2="15.5" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:changelog" /></template>
