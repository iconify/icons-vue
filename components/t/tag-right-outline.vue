<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v6-_izbqd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v6-_izbqd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tag-right-outline" /></template>
