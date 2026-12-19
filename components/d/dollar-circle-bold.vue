<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/y4bk6ebwq.css';
import '../../css/m/m80kmccgb.css';
import '../../css/r/rdyzrmbis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y4bk6ebwq"/><path class="m80kmccgb"/><path class="rdyzrmbis"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:dollar-circle-bold" /></template>
