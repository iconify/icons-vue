<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tgr5qsbbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tgr5qsbbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-star-8" /></template>
