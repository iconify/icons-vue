<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8yl1jbpy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8yl1jbpy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:air-conditioner" /></template>
