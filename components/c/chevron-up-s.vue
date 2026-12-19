<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i0u9gobjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i0u9gobjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up-s" /></template>
