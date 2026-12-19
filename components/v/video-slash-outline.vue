<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hebmc5lqe.css';
import '../../css/m/m4fc4ibpc.css';
import '../../css/a/a65ttgbec.css';
import '../../css/l/lwmluybuu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hebmc5lqe"/><path class="m4fc4ibpc"/><path class="a65ttgbec"/><path class="lwmluybuu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-slash-outline" /></template>
