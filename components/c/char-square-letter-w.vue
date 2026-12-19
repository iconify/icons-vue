<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fvaai_76q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fvaai_76q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-w" /></template>
