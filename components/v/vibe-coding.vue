<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rdg_6sbsq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rdg_6sbsq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vibe-coding" /></template>
