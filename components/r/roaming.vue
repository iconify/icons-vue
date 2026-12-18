<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g5xac0boh.css';
import '../../css/g/g3pzo9w9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="g5xac0boh"/><line x1="3" x2="14" y1="8.5" y2="8.5"/><path class="g3pzo9w9t"/><line x1="13" x2="13" y1="20" y2="16.5"/><line x1="16.5" x2="16.5" y1="20" y2="12.5"/><line x1="20" x2="20" y1="20" y2="9"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:roaming" /></template>
