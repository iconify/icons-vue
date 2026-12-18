<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t12tw_n4o.css';
import '../../css/d/dvgga9l2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t12tw_n4o"/><path class="dvgga9l2z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alert-triangle-duo-stroke" /></template>
