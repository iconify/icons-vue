<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dkrlzubvx.css';
import '../../css/n/nvnbaebno.css';
import '../../css/o/or7ylfbkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dkrlzubvx"/><path class="nvnbaebno"/><path class="or7ylfbkb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-add-bold" /></template>
