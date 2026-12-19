<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q6bilebvg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q6bilebvg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bias-detection" /></template>
