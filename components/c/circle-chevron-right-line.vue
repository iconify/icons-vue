<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ien58-5fd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ien58-5fd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-right-line" /></template>
