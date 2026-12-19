<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehon0wb3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ehon0wb3h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:head-left" /></template>
