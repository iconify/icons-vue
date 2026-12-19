<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qfmvy7x1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qfmvy7x1q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sparkles-4" /></template>
