<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wsvlmf5oy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wsvlmf5oy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:dribbble-solid" /></template>
