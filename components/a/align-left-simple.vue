<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bf0v2hblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bf0v2hblm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-left-simple" /></template>
