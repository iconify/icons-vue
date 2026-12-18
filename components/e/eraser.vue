<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tsgxu1b4y.css';
import '../../css/x/xbd0g1shf.css';
import '../../css/j/jgwjrgqxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tsgxu1b4y"><path class="xbd0g1shf"/><path class="jgwjrgqxv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:eraser" /></template>
