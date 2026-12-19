<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tbalvsb7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tbalvsb7q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-download" /></template>
