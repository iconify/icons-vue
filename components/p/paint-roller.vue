<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e171_pfxq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e171_pfxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:paint-roller" /></template>
