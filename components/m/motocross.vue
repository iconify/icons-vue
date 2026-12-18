<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rt26gobkg.css';
import '../../css/u/uu41e_bhy.css';
import '../../css/m/mmt04wbxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rt26gobkg"/><circle class="uu41e_bhy"/><path class="mmt04wbxx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:motocross" /></template>
