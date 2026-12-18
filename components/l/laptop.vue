<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r-o3kcsdk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r-o3kcsdk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:laptop" /></template>
