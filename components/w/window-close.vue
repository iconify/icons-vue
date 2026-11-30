<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osmovobxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osmovobxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:window-close" /></template>
