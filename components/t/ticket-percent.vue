<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/grs9mk8-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="grs9mk8-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ticket-percent" /></template>
