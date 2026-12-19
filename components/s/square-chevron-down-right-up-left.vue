<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hcwvdlbak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hcwvdlbak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-down-right-up-left" /></template>
