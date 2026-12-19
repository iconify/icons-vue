<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_j3swbhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_j3swbhq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-square" /></template>
