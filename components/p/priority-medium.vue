<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xno640bdm.css';
import '../../css/z/zeeubibxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="9" x2="9" y1="4" y2="14.5"/><circle class="xno640bdm"/><line x1="15" x2="15" y1="4" y2="14.5"/><circle class="zeeubibxz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:priority-medium" /></template>
