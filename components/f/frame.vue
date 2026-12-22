<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjl44gbee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjl44gbee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:frame" /></template>
