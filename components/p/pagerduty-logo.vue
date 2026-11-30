<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x-y2__hwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x-y2__hwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pagerduty-logo" /></template>
