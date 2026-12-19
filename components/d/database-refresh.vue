<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rz-0_8zyd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rz-0_8zyd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:database-refresh" /></template>
