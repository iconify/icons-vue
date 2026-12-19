<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r9da3qbvt.css';
import '../../css/l/ljtrztbdy.css';
import '../../css/t/t_tt-ybqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r9da3qbvt"/><path class="ljtrztbdy"/><path class="t_tt-ybqp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-tick-bulk" /></template>
