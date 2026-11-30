<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zcwkwmbkq.css';
import '../../css/o/o15i6bbku.css';
import '../../css/x/xfleyxklg.css';
import '../../css/g/gmhlw_2lu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zcwkwmbkq"/><path class="o15i6bbku"/><path class="o15i6bbku"/><path class="xfleyxklg"/><path class="gmhlw_2lu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shield-house-duotone" /></template>
