<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xfg8jzb3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xfg8jzb3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:uikit-logo-filled" /></template>
