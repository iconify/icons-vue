<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q4n6qd29o.css';
import '../../css/b/b9x_nebfe.css';
import '../../css/c/cvk--017m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="q4n6qd29o"/><path class="b9x_nebfe"/><circle class="cvk--017m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:thermostat" /></template>
