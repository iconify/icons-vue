<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bbf9nq7ao.css';
import '../../css/e/eg6hjpd5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bbf9nq7ao"/><line x1="10.5" x2="13.5" y1="20" y2="20"/><path class="eg6hjpd5l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:brainstorm" /></template>
