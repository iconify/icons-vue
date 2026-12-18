<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/scryy9bur.css';
import '../../css/w/w8xh5sbeq.css';
import '../../css/p/pxm31nsma.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="scryy9bur"/><path class="w8xh5sbeq"/><path class="pxm31nsma"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:heading" /></template>
