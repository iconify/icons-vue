<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxh6s3bzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxh6s3bzo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:airpod-case-open" /></template>
