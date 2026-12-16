<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j1ir2qciw.css';
import '../../css/o/onp-96maj.css';
import '../../css/w/wq64epbqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<defs><linearGradient id="SVGVhMmGdOk" x1="-45.695%" x2="100%" y1="50%" y2="50%"><stop offset="0%" class="j1ir2qciw"/><stop offset="100%" class="onp-96maj"/></linearGradient></defs><path fill="url(#SVGVhMmGdOk)" class="wq64epbqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:zx" /></template>
