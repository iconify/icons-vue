<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nvzppsddz.css';
import '../../css/l/le70xybxq.css';
import '../../css/h/hj58pf7or.css';
import '../../css/w/w86mmpmor.css';
import '../../css/n/ntr6nk9rl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nvzppsddz"/><path class="le70xybxq"/><path class="hj58pf7or"/><path class="w86mmpmor"/><path class="ntr6nk9rl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:door-closed-locked" /></template>
