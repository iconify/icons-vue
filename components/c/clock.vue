<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i43q0eb3s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i43q0eb3s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clock" /></template>
