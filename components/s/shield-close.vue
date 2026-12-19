<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nasyp_hzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nasyp_hzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-close" /></template>
