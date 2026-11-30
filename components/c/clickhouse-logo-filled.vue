<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q4evkrk9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q4evkrk9z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clickhouse-logo-filled" /></template>
