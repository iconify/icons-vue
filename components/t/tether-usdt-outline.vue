<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pi1pp8qmt.css';
import '../../css/h/h7d_fxb5i.css';
import '../../css/a/a5xt1fbnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pi1pp8qmt"/><path class="h7d_fxb5i"/><path class="a5xt1fbnq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tether-usdt-outline" /></template>
