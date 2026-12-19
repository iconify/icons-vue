<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p0tz59b5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p0tz59b5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-fat-right" /></template>
