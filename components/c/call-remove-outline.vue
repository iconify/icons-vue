<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fgt_t7bmm.css';
import '../../css/o/oyzhgubdm.css';
import '../../css/c/ch_55w7-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fgt_t7bmm"/><path class="oyzhgubdm"/><path class="ch_55w7-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:call-remove-outline" /></template>
