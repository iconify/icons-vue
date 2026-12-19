<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/au5p2-b1e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="au5p2-b1e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-3" /></template>
