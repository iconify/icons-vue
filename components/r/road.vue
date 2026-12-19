<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b788xw1mu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b788xw1mu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:road" /></template>
