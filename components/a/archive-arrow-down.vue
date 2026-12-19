<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a0ua-6bqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a0ua-6bqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:archive-arrow-down" /></template>
