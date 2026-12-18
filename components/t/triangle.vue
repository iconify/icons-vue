<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdq3zwcyj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdq3zwcyj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:triangle" /></template>
