<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/amdur6b9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="amdur6b9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-connect" /></template>
