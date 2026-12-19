<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/b-jfa_l3f.css';
import '../../css/i/i2ol32bly.css';
import '../../css/b/b6xfebcrt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b-jfa_l3f"/><path class="i2ol32bly"/><path class="b6xfebcrt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:money-send-bulk" /></template>
