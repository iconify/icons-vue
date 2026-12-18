<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n7p84ob5d.css';
import '../../css/o/o1-_w_50u.css';
import '../../css/z/zeg2-7bzq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="n7p84ob5d"/><rect class="o1-_w_50u"/><line x1="9.75" x2="14.25" y1="8.25" y2="8.25"/><line x1="9.75" x2="14.25" y1="11.25" y2="11.25"/><circle class="zeg2-7bzq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rapid-test" /></template>
