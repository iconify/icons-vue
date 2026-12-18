<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/otzbzwb-m.css';
import '../../css/l/l1q4dwbzi.css';
import '../../css/m/m-c0geb2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="otzbzwb-m"/><path class="l1q4dwbzi"/><rect class="m-c0geb2m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:light-meter" /></template>
