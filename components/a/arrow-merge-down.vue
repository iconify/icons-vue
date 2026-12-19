<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8netwb3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8netwb3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-merge-down" /></template>
