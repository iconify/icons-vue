<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/reolukn5f.css';
import '../../css/t/tbv1ubc9c.css';
import '../../css/j/j1cmipagw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="reolukn5f"/><circle class="tbv1ubc9c"/><circle class="j1cmipagw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hospital-bed" /></template>
