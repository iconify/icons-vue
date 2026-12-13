<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f10s479ow.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/og3s_4t2x.css';
import '../../css/m/m2ie_nhnm.css';
import '../../css/b/b39f47ddf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f10s479ow secondary"/><g class="dt0cm9dhy primary"><path class="og3s_4t2x"/><path class="m2ie_nhnm"/><path class="b39f47ddf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:qwen-duo" /></template>
