<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lzc173bzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lzc173bzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sqlite-logo" /></template>
