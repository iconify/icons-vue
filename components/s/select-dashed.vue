<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q_9agf84j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q_9agf84j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:select-dashed" /></template>
