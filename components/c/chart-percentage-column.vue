<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9y5ryb7n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y9y5ryb7n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-percentage-column" /></template>
