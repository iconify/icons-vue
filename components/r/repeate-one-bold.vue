<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gqp5zskzw.css';
import '../../css/t/t7khuek7v.css';
import '../../css/h/hlim0-bwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gqp5zskzw"/><path class="t7khuek7v"/><path class="hlim0-bwq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:repeate-one-bold" /></template>
