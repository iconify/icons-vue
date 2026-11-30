<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/n/nb_catcjy.css';
import '../../css/l/l72z6ob4q.css';
import '../../css/x/xavbjfy9t.css';
import '../../css/y/yyswytbkd.css';
import '../../css/g/g41fpu6mn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="nb_catcjy"/><path class="l72z6ob4q"/><path class="xavbjfy9t"/><path class="yyswytbkd"/><path class="g41fpu6mn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rotate-ccw-key-duotone" /></template>
