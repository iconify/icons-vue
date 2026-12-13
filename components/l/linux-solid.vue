<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z5m6f2bqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z5m6f2bqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:linux-solid" /></template>
