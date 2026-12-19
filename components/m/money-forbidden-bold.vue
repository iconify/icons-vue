<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cwnpgv3-c.css';
import '../../css/x/xion5pbdh.css';
import '../../css/u/uege8vbyu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cwnpgv3-c"/><path class="xion5pbdh"/><path class="uege8vbyu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:money-forbidden-bold" /></template>
