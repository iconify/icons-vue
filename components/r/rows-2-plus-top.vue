<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qfci4kbqd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qfci4kbqd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:rows-2-plus-top" /></template>
