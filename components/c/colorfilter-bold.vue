<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mirw1lbyi.css';
import '../../css/p/pb_gkvb_t.css';
import '../../css/o/osay2ob1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mirw1lbyi"/><path class="pb_gkvb_t"/><path class="osay2ob1t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:colorfilter-bold" /></template>
