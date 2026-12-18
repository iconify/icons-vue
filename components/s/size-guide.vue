<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lgxd-lbdb.css';
import '../../css/b/bbq-2zb3p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lgxd-lbdb"/><line x1="8.75" x2="15.25" y1="14" y2="14"/><path class="bbq-2zb3p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:size-guide" /></template>
