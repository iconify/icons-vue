<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/td3bdqb4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="td3bdqb4c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:loader-90" /></template>
