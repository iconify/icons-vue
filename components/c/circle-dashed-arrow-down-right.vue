<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lvavbtbfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lvavbtbfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-arrow-down-right" /></template>
