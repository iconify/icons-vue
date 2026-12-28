<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ic-ho0nff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ic-ho0nff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:chart-bar-descending" /></template>
