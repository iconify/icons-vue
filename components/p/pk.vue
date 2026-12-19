<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m36hcgvyd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m36hcgvyd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pk" /></template>
