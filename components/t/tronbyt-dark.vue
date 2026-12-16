<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p_4sp570q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="p_4sp570q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tronbyt-dark" /></template>
