<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xo9bvn1yl.css';
import '../../css/j/jkjezzrey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="xo9bvn1yl"/><path class="jkjezzrey"/><line x1="14.95" x2="20.5" y1="14.95" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lollipop" /></template>
