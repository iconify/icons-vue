<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ixztb4buo.css';
import '../../css/b/bi0rzibyx.css';
import '../../css/i/ieh1o0bgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ixztb4buo"/><circle class="bi0rzibyx"/><line x1="3" x2="7.75" y1="3" y2="7.75"/><path class="ieh1o0bgc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cash-in" /></template>
