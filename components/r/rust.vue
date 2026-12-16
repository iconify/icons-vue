<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yth8ydblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yth8ydblm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:rust" /></template>
