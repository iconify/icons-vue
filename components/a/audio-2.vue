<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/px82u7b6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="px82u7b6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:audio-2" /></template>
