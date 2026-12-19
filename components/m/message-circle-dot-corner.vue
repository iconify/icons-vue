<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oyt24fm3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oyt24fm3h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-dot-corner" /></template>
