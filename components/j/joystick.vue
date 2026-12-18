<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ei3qcr7sy.css';
import '../../css/z/z2o0ujiuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ei3qcr7sy"/><line x1="12" x2="12" y1="16" y2="10"/><circle class="z2o0ujiuj"/><line x1="17" x2="17" y1="16" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:joystick" /></template>
