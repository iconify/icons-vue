<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xwbu7abpu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xwbu7abpu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:shopping-bag-clock-solid" /></template>
