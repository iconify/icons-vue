<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y147et0vp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y147et0vp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-arrow-left" /></template>
