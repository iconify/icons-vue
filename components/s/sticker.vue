<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpgqngefi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpgqngefi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sticker" /></template>
