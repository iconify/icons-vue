<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ou244bblc.css';
import '../../css/m/malqmdu6o.css';
import '../../css/r/r27u22byj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ou244bblc"/><circle class="malqmdu6o"/><path class="r27u22byj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wasp" /></template>
