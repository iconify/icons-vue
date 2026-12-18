<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fz-sve5ua.css';
import '../../css/g/gtl74zs9g.css';
import '../../css/l/lzpoad8oa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fz-sve5ua"/><path class="gtl74zs9g"/><path class="lzpoad8oa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wireless-charger" /></template>
