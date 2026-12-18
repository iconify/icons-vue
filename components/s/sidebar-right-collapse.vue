<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/l/lxjzt-y8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="14.5" x2="14.5" y1="3" y2="21"/><path class="lxjzt-y8t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sidebar-right-collapse" /></template>
