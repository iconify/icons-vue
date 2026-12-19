<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xujmvtb9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xujmvtb9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-horiz-distribute-center" /></template>
