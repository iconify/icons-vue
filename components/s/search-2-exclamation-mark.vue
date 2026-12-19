<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oa9l99b4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oa9l99b4s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-2-exclamation-mark" /></template>
