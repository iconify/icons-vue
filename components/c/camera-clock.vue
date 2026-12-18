<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l7etk_afd.css';
import '../../css/s/s8on5bccf.css';
import '../../css/a/am7e-zb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l7etk_afd"/><path class="s8on5bccf"/><path class="am7e-zb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:camera-clock" /></template>
