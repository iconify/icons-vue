<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/li435_bzf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="li435_bzf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-right-s" /></template>
