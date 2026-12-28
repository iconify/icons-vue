<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x3m-8ab3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x3m-8ab3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-horizontal-space-between" /></template>
