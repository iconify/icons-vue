<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g7z6u0b4s.css';
import '../../css/d/dkrlzubvx.css';
import '../../css/n/nvnbaebno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g7z6u0b4s"/><path class="dkrlzubvx"/><path class="nvnbaebno"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-receive-bold" /></template>
