<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ybg6uvf5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ybg6uvf5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:control" /></template>
