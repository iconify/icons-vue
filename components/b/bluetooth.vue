<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ly-5lubjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ly-5lubjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bluetooth" /></template>
