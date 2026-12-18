<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s_ugj8b6g.css';
import '../../css/t/t6nmedcbw.css';
import '../../css/z/zo5c8878p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s_ugj8b6g"/><circle class="t6nmedcbw"/><path class="zo5c8878p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:medal" /></template>
