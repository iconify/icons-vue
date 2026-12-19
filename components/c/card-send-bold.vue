<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/imrz7xbtd.css';
import '../../css/d/dkrlzubvx.css';
import '../../css/n/nvnbaebno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="imrz7xbtd"/><path class="dkrlzubvx"/><path class="nvnbaebno"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-send-bold" /></template>
