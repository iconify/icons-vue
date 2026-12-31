<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sy_wg1brs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sy_wg1brs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:text-margins" /></template>
