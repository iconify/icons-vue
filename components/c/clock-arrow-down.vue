<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ucs7_ohzj.css';
import '../../css/b/bjbh1koxw.css';
import '../../css/w/wr5yvxoys.css';
import '../../css/v/vilt6gvlp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ucs7_ohzj"/><path class="bjbh1koxw"/><path class="wr5yvxoys"/><path class="vilt6gvlp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clock-arrow-down" /></template>
