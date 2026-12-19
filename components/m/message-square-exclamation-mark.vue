<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rdz-yh62o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rdz-yh62o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-exclamation-mark" /></template>
