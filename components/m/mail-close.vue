<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nw1dyhk8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nw1dyhk8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-close" /></template>
