<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pq197bcbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pq197bcbg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-risk" /></template>
