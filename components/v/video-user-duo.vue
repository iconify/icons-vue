<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zhnojdbpi.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/c6x0vbbwk.css';
import '../../css/x/xa53su97y.css';
import '../../css/j/j9ockibvs.css';
import '../../css/o/o41k_z7_s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary zhnojdbpi"/><g class="dt0cm9dhy primary"><path class="c6x0vbbwk"/><path class="xa53su97y"/><path class="j9ockibvs"/><path class="o41k_z7_s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:video-user-duo" /></template>
