<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a7qac6bxx.css';
import '../../css/c/c9298xbwj.css';
import '../../css/k/k5hn8hb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a7qac6bxx"/><path class="c9298xbwj"/><path class="k5hn8hb0v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ghost-outline" /></template>
