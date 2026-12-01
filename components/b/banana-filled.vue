<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/etf0wcc_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="etf0wcc_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:banana-filled" /></template>
