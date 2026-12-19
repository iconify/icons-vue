<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/q/q0mdgrbeo.css';
import '../../css/j/jkcm6ztfe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="q0mdgrbeo"/><path class="jkcm6ztfe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrange-square-bulk" /></template>
