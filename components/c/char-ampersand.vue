<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/clu3tgb4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="clu3tgb4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-ampersand" /></template>
