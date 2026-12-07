<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jzodehhql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jzodehhql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chevrons-to-axis-dashed-vertical" /></template>
