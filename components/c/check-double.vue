<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmvd3yd-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmvd3yd-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:check-double" /></template>
