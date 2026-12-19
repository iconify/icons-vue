<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eypmyt_ly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eypmyt_ly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loader-3" /></template>
