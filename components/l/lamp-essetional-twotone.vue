<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zh7c7wbgu.css';
import '../../css/i/i_8ud-b8d.css';
import '../../css/c/cp_alsbmm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zh7c7wbgu"/><path class="i_8ud-b8d"/><path class="cp_alsbmm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-essetional-twotone" /></template>
