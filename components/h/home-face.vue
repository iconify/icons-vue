<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tt43wd9vh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tt43wd9vh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-face" /></template>
