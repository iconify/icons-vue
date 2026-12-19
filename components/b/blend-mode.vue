<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7e98sgcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i7e98sgcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:blend-mode" /></template>
