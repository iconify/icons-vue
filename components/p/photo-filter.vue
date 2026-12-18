<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q3iyseb4z.css';
import '../../css/q/q4j34qtyt.css';
import '../../css/l/lrvazm3gp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="q3iyseb4z"/><circle class="q4j34qtyt"/><circle class="lrvazm3gp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:photo-filter" /></template>
