<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lr7nknvqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7nknvqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:laptop" /></template>
