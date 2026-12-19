<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tmactvolu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tmactvolu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-2-arrow-up" /></template>
