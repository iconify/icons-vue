<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q2uj567an.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q2uj567an"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:microservice" /></template>
