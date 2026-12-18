<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/aoe6evbes.css';
import '../../css/p/p6it_drah.css';
import '../../css/t/tvj9lpkdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="aoe6evbes"/><path class="p6it_drah"/><path class="tvj9lpkdj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:webhook" /></template>
