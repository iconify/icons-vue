<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zkp7549zq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zkp7549zq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-split-left" /></template>
