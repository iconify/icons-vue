<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/llszo2tny.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yoqei553j.css';
import '../../css/x/xad6mo6lm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="llszo2tny secondary"/><g class="dt0cm9dhy primary"><path class="yoqei553j"/><path class="xad6mo6lm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:list-pen-duo" /></template>
