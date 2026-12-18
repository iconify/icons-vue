<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nx04eyvbm.css';
import '../../css/g/gd98bsbpb.css';
import '../../css/g/gaq0ebt3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nx04eyvbm"/><path class="gd98bsbpb"/><circle class="gaq0ebt3q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rat" /></template>
