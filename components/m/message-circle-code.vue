<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ie_-wsb6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ie_-wsb6h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-code" /></template>
