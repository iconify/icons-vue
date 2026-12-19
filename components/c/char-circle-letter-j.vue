<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wn-uv-f6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wn-uv-f6w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-j" /></template>
