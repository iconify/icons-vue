<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l2y1elb3t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l2y1elb3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-up-bracket" /></template>
