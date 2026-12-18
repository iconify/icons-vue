<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a08dc5bdr.css';
import '../../css/b/b5061ccii.css';
import '../../css/m/m4w18t1tv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="a08dc5bdr"/><path class="b5061ccii"/><line x1="19.25" x2="19.25" y1="4.5" y2="13"/><circle class="m4w18t1tv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:suspicious-activity" /></template>
