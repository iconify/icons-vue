<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lga0aebhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lga0aebhu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-medium" /></template>
