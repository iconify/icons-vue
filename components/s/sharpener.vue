<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/th125_48b.css';
import '../../css/t/tb-33syjm.css';
import '../../css/b/b7x_ohb9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="th125_48b"/><path class="tb-33syjm"/><circle class="b7x_ohb9z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sharpener" /></template>
