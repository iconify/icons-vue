<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oqw-4zj_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oqw-4zj_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cards" /></template>
