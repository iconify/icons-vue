<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aq6uv3rwl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aq6uv3rwl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:certificate-2" /></template>
