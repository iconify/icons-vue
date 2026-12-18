<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p6-6dbj6l.css';
import '../../css/i/ieryh439x.css';
import '../../css/k/kmo4hkd3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p6-6dbj6l"/><path class="p6-6dbj6l"/><path class="ieryh439x"/><path class="kmo4hkd3n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wave" /></template>
