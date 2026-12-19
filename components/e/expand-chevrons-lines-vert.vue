<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t_eo5-38s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t_eo5-38s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-chevrons-lines-vert" /></template>
