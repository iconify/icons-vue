<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r19sxlylp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r19sxlylp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:status-up-bold" /></template>
