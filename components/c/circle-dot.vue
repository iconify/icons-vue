<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vvfqj9kyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vvfqj9kyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot" /></template>
