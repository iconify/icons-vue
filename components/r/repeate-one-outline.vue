<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/haq1j0b5g.css';
import '../../css/c/cduyxcb0r.css';
import '../../css/b/b4opcoitq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="haq1j0b5g"/><path class="cduyxcb0r"/><path class="b4opcoitq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:repeate-one-outline" /></template>
