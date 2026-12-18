<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j5n0k2wgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j5n0k2wgt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-left-wide" /></template>
