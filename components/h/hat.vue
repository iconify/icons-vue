<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yln30lb-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yln30lb-h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hat" /></template>
