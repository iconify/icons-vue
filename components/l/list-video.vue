<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5w7gb4fg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5w7gb4fg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:list-video" /></template>
