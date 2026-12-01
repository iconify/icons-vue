<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrapkjboy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrapkjboy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-number-3-filled" /></template>
