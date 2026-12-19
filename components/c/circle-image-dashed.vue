<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zmbpf8jeo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zmbpf8jeo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-dashed" /></template>
