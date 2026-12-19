<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj3_-ob_d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj3_-ob_d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-column-width" /></template>
