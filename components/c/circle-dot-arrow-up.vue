<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yhp4wpdml.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yhp4wpdml"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-arrow-up" /></template>
