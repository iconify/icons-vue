<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g435s8bon.css';
import '../../css/a/arzf6c7nq.css';
import '../../css/a/ar7ia8bqh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g435s8bon"/><path class="arzf6c7nq"/><path class="ar7ia8bqh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:main-component-outline" /></template>
