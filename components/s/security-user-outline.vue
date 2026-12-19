<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/b2b_zfb0l.css';
import '../../css/g/ghq9dlbdl.css';
import '../../css/g/g0yvusbne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b2b_zfb0l"/><path class="ghq9dlbdl"/><path class="g0yvusbne"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-user-outline" /></template>
