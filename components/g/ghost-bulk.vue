<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fywor7srb.css';
import '../../css/c/c9298xbwj.css';
import '../../css/l/lhxwnpb9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fywor7srb"/><path class="c9298xbwj"/><path class="lhxwnpb9x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ghost-bulk" /></template>
