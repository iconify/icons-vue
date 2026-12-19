<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj61xob9k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj61xob9k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-split-left-round" /></template>
