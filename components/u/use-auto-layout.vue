<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zj14kj5tq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zj14kj5tq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:use-auto-layout" /></template>
