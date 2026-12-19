<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9utz_bjf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y9utz_bjf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lightbulb-lightning" /></template>
