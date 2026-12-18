<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xfwdj8b_f.css';
import '../../css/s/s9d8c4bsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xfwdj8b_f"/><line x1="15" x2="15" y1="6" y2="7.5"/><path class="s9d8c4bsj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ticket-plus" /></template>
