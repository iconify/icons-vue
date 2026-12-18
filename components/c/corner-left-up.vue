<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ig3yy-brq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ig3yy-brq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-left-up" /></template>
