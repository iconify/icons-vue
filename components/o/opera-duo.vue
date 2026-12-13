<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sg51kl-zz.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pzji0ibkx.css';
import '../../css/c/c3v2v8xks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary sg51kl-zz"/><g class="dt0cm9dhy primary"><path class="pzji0ibkx"/><path class="c3v2v8xks"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:opera-duo" /></template>
