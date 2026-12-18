<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i7d6-cb6b.css';
import '../../css/n/n8x4ifb9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="i7d6-cb6b"/><line x1="4.46" x2="11.54" y1="19.04" y2="11.96"/><path class="n8x4ifb9h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pills" /></template>
