<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nky4ubb7e.css';
import '../../css/q/qhks4cbrx.css';
import '../../css/v/v0yfvubhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nky4ubb7e"/><path class="qhks4cbrx"/><circle class="v0yfvubhr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cast" /></template>
