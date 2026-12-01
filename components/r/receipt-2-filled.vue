<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s1zy869kd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s1zy869kd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:receipt-2-filled" /></template>
