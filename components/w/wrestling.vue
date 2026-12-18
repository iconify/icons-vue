<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gv9bzpn1y.css';
import '../../css/q/qeagblzyp.css';
import '../../css/a/arxkfd95z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="gv9bzpn1y"/><circle class="qeagblzyp"/><path class="arxkfd95z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wrestling" /></template>
