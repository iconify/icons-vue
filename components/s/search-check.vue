<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ymps5-bbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ymps5-bbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-check" /></template>
