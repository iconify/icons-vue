<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d7z5v5b_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d7z5v5b_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:alarm-simple" /></template>
