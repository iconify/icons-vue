<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/myawrwe9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="myawrwe9h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-chevron-up-left" /></template>
