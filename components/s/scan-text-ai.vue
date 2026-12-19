<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ofhdpkd_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ofhdpkd_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-text-ai" /></template>
