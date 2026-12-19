<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oki4d-emq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oki4d-emq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-management" /></template>
