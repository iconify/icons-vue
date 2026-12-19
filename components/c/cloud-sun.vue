<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/inmau9b3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="inmau9b3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-sun" /></template>
