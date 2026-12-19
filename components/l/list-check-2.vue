<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qcqhjdeaq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qcqhjdeaq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-check-2" /></template>
