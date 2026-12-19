<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h4j2x9wju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h4j2x9wju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:color" /></template>
