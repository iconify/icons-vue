<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv0tf0xoq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nv0tf0xoq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:privacy" /></template>
