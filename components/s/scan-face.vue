<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yx5_-xbhe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yx5_-xbhe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-face" /></template>
