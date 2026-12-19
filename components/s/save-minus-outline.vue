<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w0jz75bnn.css';
import '../../css/n/nn8pagblv.css';
import '../../css/x/xp8du69qo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w0jz75bnn"/><path class="nn8pagblv"/><path class="xp8du69qo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:save-minus-outline" /></template>
