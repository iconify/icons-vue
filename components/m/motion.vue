<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/re2xxeb9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="re2xxeb9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:motion" /></template>
